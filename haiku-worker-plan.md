# Haiku Worker Plan: Cheaper Context for Claude Code

Goal: keep Sonnet/Opus as the main agent, and offload bulk reading and boilerplate
writing to Haiku through a direct Anthropic API call. Modeled on Spotify's
"Portal / Shunt" design (bulk-reader and code-writer workers behind hooks, scripts
and skills), with Haiku replacing Gemini Flash.

## 1. Why this design

- Coding agents burn tokens reading files and generating repetitive code, regardless
  of how hard the task is.
- A local script can read files and send them to a worker **without printing them
  into the main agent's context**. That is where the savings come from.
- Spotify reported ~90% fewer main-agent tokens on bulk-read scenarios (e.g.
  75,990 -> 4,148 for a source + test file pair).
- Rules in CLAUDE.md alone were unreliable (Claude ignores them). Hooks make the
  routing deterministic.

## 2. Architecture

```
Claude (Sonnet/Opus)
   |  tries to Read a large file
   v
PreToolUse hook --- denies, reason: "use the bulk-read skill" ---> Claude
   |
   v
Claude invokes skill -> runs scripts/bulk_read.py "<question>" <paths...>
   |
   v
Script reads files, wraps in <file path="..."> tags, calls Messages API
(model: Haiku, our own system prompt, no tools)
   |
   v
Concise answer printed to stdout -> only this enters Claude's context
```

Code-write path is the mirror image: `scripts/code_write.py "<spec>" <reference-file>
[target]` -> Haiku -> fences stripped -> written to disk, never passing through
Claude's context.

## 3. Why the direct API (not `claude -p`)

- Full control: the request contains only our system prompt and one user message.
  `claude -p` adds Claude Code's default system prompt, tool definitions, env
  context and CLAUDE.md unless carefully stripped.
- Uses team API credits.
- No hook recursion (the worker is not a Claude Code session, so our hooks never
  fire on it).
- Exact token usage is returned in the API response, so savings are measurable.

## 4. Components

Packaged as a Claude Code plugin so it installs once and applies to every project.

```
haiku-worker/
  .claude-plugin/plugin.json
  hooks/hooks.json            # PreToolUse registrations
  hooks/guard_read.py         # Read + Bash guards
  scripts/bulk_read.py
  scripts/code_write.py
  scripts/worker_common.py    # API call, retries, logging, config
  skills/bulk-read/SKILL.md
  skills/code-write/SKILL.md
  prompts/bulk_reader.md      # worker system prompt
  prompts/code_writer.md      # worker system prompt
  config.json                 # thresholds, model id, limits
  README.md
```

### 4.1 `bulk_read.py`

- Args: `<question> <path...>`; optional `--max-bytes`.
- Reads each file, wraps as `<file path="...">...</file>`, with the question placed
  after the files.
- Calls the Messages API: `model` from config (default Haiku, currently
  `claude-haiku-5-5`; confirm the id in the Anthropic docs before use),
  `temperature: 0.2`, `max_tokens` ~1500, no tools.
- Prints the answer only. Prints a one-line footer with worker token counts to
  **stderr** (for logging, kept out of Claude's context).
- Errors: on API failure, exit non-zero with a clear message so Claude falls back
  to a targeted read.

Worker system prompt (`bulk_reader.md`), gist:
- Answer only the question; do not summarize the files generally.
- Return concise structured findings: names, signatures, one-line behavior.
- Include identifiers so the caller can grep for them. Do not report line numbers
  as authoritative (Spotify found worker line numbers unreliable).
- If the answer is not in the files, say so. Never guess.

### 4.2 `code_write.py`

- Args: `<spec> <reference-file> [--target PATH]`.
- Reference file is required: it carries import style, helpers, naming and test
  structure. The spec carries the behavior.
- System prompt: return code only, no prose; match the reference conventions.
- Strips Markdown fences. With `--target`, refuses to overwrite an existing file
  unless `--force`; otherwise prints to stdout.
- Always prints a one-line "wrote N lines to PATH" confirmation, not the code.

### 4.3 Hooks

`guard_read.py` registered for `PreToolUse`:

| Matcher | Behavior |
|---|---|
| `Read` | If no `offset`/`limit` and file exceeds `read_line_threshold` (default 350 lines), **deny** with a reason pointing to the bulk-read skill and mentioning that offset/limit reads are allowed. |
| `Bash` | Detect `cat`, `head`, `tail`, `sed -n`, `less` on files over the threshold; deny with the same redirect. Pass everything else. |

Notes:
- Targeted reads (with offset/limit) always pass, so Claude can pull exact code
  before editing.
- Fail open: if the hook errors, allow the call. A broken hook must never block work.
- Thresholds live in `config.json`. Line count is a rough proxy for tokens; consider
  also checking byte size.
- Exempt paths via config (e.g. lockfiles, generated files you want read in full).

### 4.4 Skills

- `bulk-read`: when to use (large files, "where/what does X do" across files),
  exact command syntax, how to phrase a good question, and the rule: **after getting
  the summary, do a targeted read of the exact code before editing it.**
- `code-write`: when to use (config stubs, test scaffolds, repetitive modules that
  follow an existing example), how to write a specification, and the rule: **review
  and run tests on generated code.**

## 5. Scope rules (what NOT to delegate)

Keep with the main model:
- Debugging, especially concurrency and intermittent bugs (Spotify's worker missed a
  thread-safety bug the main model caught).
- Architecture and design decisions.
- Security- or safety-critical code.
- Precise edits: always re-read the original lines first.

Skip delegation for small files (latency outweighs savings).

## 6. API key and config handling

- Key in an environment variable (`ANTHROPIC_API_KEY`, or a dedicated one for the
  worker). Never in the repo or plugin files.
- Prefer a separate key/workspace for the worker so its spend is attributable
  and has its own limits.
- Confirm with the team how credits are scoped before wiring it up.
- Scripts must never print the key, and logs must not include file contents.

## 7. Measurement

Log one JSON line per call to a local file (outside the repo): timestamp, script,
file count, bytes read, worker input/output tokens, latency, and outcome.

Success criteria to evaluate after 1-2 weeks:
1. Main-agent tokens per task (compare sessions with and without the plugin).
2. Worker tokens and dollar cost vs. main-model tokens saved (the worker still
   reads everything; savings depend on price difference, repeated calls, caching).
3. Rework rate: how often Claude has to re-read the original after a summary
   because the summary was wrong or incomplete.
4. Added latency per delegated call.

If rework is high or savings are small, raise the line threshold or narrow the
delegation scope.

## 8. Rollout phases

1. **Prototype (small):** `worker_common.py` + `bulk_read.py` + prompt. Test by
   hand on 3 large files from a real repo. Verify the request contains only the
   intended payload (check usage numbers on a trivial input).
2. **Wire up:** read guard hook + `bulk-read` skill. Use in real sessions; read
   the logs.
3. **Code writer:** `code_write.py` + skill, trying it on boilerplate tasks with
   tests as the check.
4. **Bash guard + plugin packaging:** add the Bash matcher, package as a plugin,
   write the README, and install on a second machine.
5. **Review metrics** (section 7) and tune thresholds and prompts.

## 9. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Lossy summaries mislead edits | Skill mandates targeted re-read before editing; prompt forbids guessing |
| Worker line numbers wrong | Prompt asks for identifiers; Claude greps/reads to locate |
| Hook blocks legitimate work | Fail open; offset/limit always allowed; path exemptions; easy disable flag |
| Latency on small files | Threshold; skill says skip small files |
| Cost higher than expected | Per-call logging; worker max_tokens cap; separate key with spend limits |
| Sensitive code sent to the API | Same Anthropic data terms as the main model; add path/secret-file denylist (`.env`, keys) that the scripts refuse to read |
| Generated code is subtly wrong | Required review and test run; reference file required |

## 10. Open questions

- Exact Haiku model id and pricing to use (verify against current docs).
- Which team API workspace/key and spend limit to use.
- Initial thresholds: 350 lines mirrors Spotify's default; tune on our repos.
- Whether to add prompt caching on repeated reads of the same files.
- Whether to also expose the worker as a local MCP tool for non-Claude-Code clients.
