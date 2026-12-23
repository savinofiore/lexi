# jev

A three-level decision layer on [TypeSafe](https://typesafe.ai)'s **Jev**, a model that answers closed
questions with calibrated probabilities. Jev never decides on its own: it answers yes/no, scores and choices,
and the code turns those numbers into a decision through fixed thresholds.

| Level | What it decides | Claude Code | Pi |
|---|---|---|---|
| **Router** | model and effort, once per session (and per subagent on Claude Code) | `hooks/router.ts` | `pi/extensions/jev-router/` |
| **Compact** | which tool calls to keep, truncate or drop when compacting, without rewriting anything | `hooks/compact.ts` | `pi/extensions/jev-compact/` |
| **Review** | the verdict on a diff, computed in code from Jev's answers; the agent takes the handoff | `skills/code-review/` | `pi/skills/jev-code-review/` |

Thresholds and questions live once, in `shared/` (router and compact) and `review/` (review), and both runtimes
import them: they cannot drift apart. With lexi, the review runs after the last GREEN of the bug and feature
flows.

## Requirements

- `TYPESAFE_API_KEY`: under `env` in the project's `.claude/settings.local.json`, one key per project.
  Claude Code merges that file's `env` itself; on Pi the router, compaction and review read the file directly.
  A shell export also works and wins. The file must be gitignored
  (`git check-ignore .claude/settings.local.json`): never put the key in a settings file that is committed.
  Without it every level stays off and says so once.
- Python 3 for the review (standard library only; lexi already needs it).
- Claude Code ≥ 2.1.276 for the router and compaction hooks.

## Install and opt in

**Claude Code** — the Jev layer ships inside lexi (since 0.12.0): installing `lexi@lexi` installs it, and the standalone `jev` plugin is a deprecation stub (`/plugin uninstall jev@lexi`). Then run `/lexi:init` in the project.

Jev is required: `init` checks its prerequisites, writes `"jev": {}` in `.lexi.json` (its settings) and, in the
project's `.claude/settings.json`, `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1` (the hooks module stays off without it)
and `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=50`. It also writes two project shims, `.claude/skills/code-review/SKILL.md`
and `.claude/skills/review/SKILL.md`, that hand off to `jev:code-review`: a project skill replaces the built-in
skill of the same name, and `/review` needs its own file. Commit them so the team shares the review; delete them
to get the built-in review back. The project folder must be trusted, or Claude Code reads neither the project
`env` nor its skills.

The settings value alone is not enough yet. While Claude Code's plugin-hooks rollout is off server-side, the
flag counts only in the environment of the `claude` process; the settings `env` is applied too late. Add
`export CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1` to your shell profile (`~/.zshrc`, `~/.bashrc`) and open a new
session; every teammate needs it. The debug log shows `hooks module lexi@lexi not loaded` when it is missing.
`review.py` does not use hooks, so the review works either way.

Pi has no built-in code review, so there is nothing to replace: the skill is `/skill:jev-code-review`.

**Pi** — jev ships inside the lexi package. `/skill:lexi-init` asks which model to use per tier and writes a
`jev` object in `.lexi.json`. Any lexi project (one with `.lexi.json`) runs the extensions, with or without that object.

```json
{ "jev": { "tiers": { "fast": "claude-sonnet", "balanced": "claude-opus", "deep": "claude-opus" } } }
```

`tiers` is optional (those are the defaults). A bare id or family resolves on the provider the session already
runs on, to the newest model of that family there (`claude-opus` → `claude-bridge/claude-opus-5` on a
bridge session); `provider/id` pins a tier to that provider exactly. It also sets `compaction.modelOverrides[<model>].reserveTokens` in
`.pi/settings.json` to half each model's context window, so compaction runs at ~50%.

## Router

On the first prompt, Jev classifies the task: tier (`trivial`, `fast`, `balanced`, `deep`), effort (`low` … `xhigh`)
and risk. The choice is applied once and then held for the whole session, so the prompt cache is never thrown
away; a manual `/model` is never overridden. Going up needs confidence ≥ 0.3, going down ≥ 0.6; risk > 0.7
forces `deep` with effort at least `xhigh`; `deep` alone runs at least `high`, every other session at least `medium`
(the starting point for Sonnet 5.6 and Opus 5.6: lower levels check their work less). If Jev does not answer (1.5 s timeout, error), the next prompt asks
again.

On Claude Code every subagent spawn (forks excepted) is classified on its own: `trivial → haiku`,
`fast → sonnet`, `balanced → opus`, `deep → opus`. Sessions and subagents both get the alias, which Claude Code
resolves to the newest model of the family. Opus 5.5 beats Fable 5.1 at every cost point, so `deep`
is Opus at a higher effort. Haiku 5.5 takes read-only work and mechanical edits already spelled out (typo,
rename, a described change) at 1/20 of Sonnet's price. A session is never put on haiku: it holds its model to
the end, so `trivial` stays at `fast`. On Pi subagent models are pinned by the subagent extension and left alone.

You see `[jev-router] session: sonnet · effort medium` in the transcript and `jev · …` in the status line.

**lexi flow.** In a project with `.lexi.json`, every prompt that is not a slash command also gets a second
question, `bug`, `feature`, `open` or `none` (`shared/flow-policy.ts`). At confidence ≥ 0.6 the answer rides
along as hidden context ordering the matching skill (`lexi:bug`, `lexi:feature`, `lexi:grill`), with a way out
to `lexi:lexi` when it is clearly wrong; below 0.6 it only points at `lexi:lexi`; `none` adds nothing. Unlike
the model, the flow is asked on every prompt: each prompt can be a new task. On Pi the same answer arrives as a
hidden message. A Jev failure leaves the prompt as typed; lexi's own one-line session hint still applies.

Each routed prompt shows one line, `[jev-flow] bug (0.82) → lexi:bug` (or `→ lexi:lexi` below 0.6); `none`
stays in the debug log.

## Compact

Native compaction replaces the conversation with a summary, and paths, line numbers and exact errors can drift.
Here Jev sees the structure of the conversation (without tool result contents) and, per tool call, decides
whether to keep it, truncate its result to 300 characters, or drop it with its result. What stays is verbatim;
user and assistant text is never touched. It falls back to the native summary when the key is missing, Jev does
not answer within 8 s, the answer is invalid, there is no candidate call, or the reduction is under 30%: below
that, rewriting the prompt cache does not pay off.

On Pi compaction can only return text, so the kept history is written back verbatim as text
(`[User]: …`, `[Assistant tool calls]: …`, `[Tool result <tool>]: …`) under a header saying it is not a summary.

## Review

```sh
python3 jev/review/review.py --working                        # uncommitted changes, new files included
python3 jev/review/review.py --git $(git merge-base HEAD main)  # the branch's commits
python3 jev/review/review.py --diff pr.diff --title "..." --description "..."
python3 jev/review/review.py ... --json                       # for CI and the skills
python3 jev/review/review.py ... --escalate                   # the handoff as a ready prompt
python3 jev/review/review.py ... --compare before.json        # after a fix: per-check deltas
```

Exit codes: 0 MERGE, 1 NITS/CONVENTIONS/QUALITY ("fix before merge, no risk outside the codebase"), 2 SECURITY
REVIEW, 3 BLOCK, 4 error. A diff over Jev's request ceiling (`max_request_tokens` in `policy.json`, ~40K tokens
with the questions) is split into parts of whole files, one parallel call each (~2 s, ~$0.002 a call), and the
answers merged per check: the worst part wins, except checks marked `"aggregate": "min"` (`docs_only`,
`outside_test_perimeter`) that must hold for every part. Files are ordered by the most severe lane their critical
checks feed (BLOCK first: tests, secret-looking files), then the rest; lockfiles, generated code, docs and agent
tooling (`drop_first_patterns`) go last. Past `max_parts` (32) the rest is omitted, the JSON says so
(`omitted_files`, `suspended_checks`) and the rules on `higher_is_better` checks (`adds_tests`,
`description_matches`) are suspended: absence is not provable on a partial diff. Every merged number remembers
the part that produced it: the handoff's `files` for that check come from that part only. From an agent: `/lexi:code-review` (Claude Code; `/code-review` and `/review` too in a project `init` set up) or
`/skill:jev-code-review` (Pi).

| File | Holds |
|---|---|
| `review/checks.json` | the core questions: generic risk (secrets, injection, auth, weakened tests, API breaks, migrations…) and code quality (nesting, length, parameters, naming, duplication, over-engineering…) |
| `review/policy.json` | the lanes BLOCK → SECURITY REVIEW → CONVENTIONS → QUALITY → NITS → MERGE, one threshold per check, the uncertainty band, state limits |
| `review/review.py` | the CLI: builds the state, calls Jev, applies the policy. No question, threshold or check name lives here |

Jev says *that* there is a problem and how likely, not *where*. The JSON carries a `handoff`: every fired rule
to `locate` (`path:line` and the minimal fix), every critical check in the 0.35–0.65 band to `verify`, every
check with `escalate_to` to `delegate`. After the fix, `--compare` reruns Jev: the fix is judged by the
numbers, not by opinion.

The state also carries `.lexi.json` → `testable` as `testable_paths`, so `outside_test_perimeter` knows where
a unit test is expected.

### Project conventions: `.lexi/review.json`

The CONVENTIONS lane ships empty. A project fills it:

```json
{
  "checks": {
    "layer_bypass": {
      "label": "Layer bypass",
      "critical": false,
      "higher_is_better": false,
      "escalation_patterns": ["components/", "pages/"],
      "type": "noul",
      "instructions": { "question": "Does a UI file in `diff` call the HTTP client directly instead of going through a repository?" },
      "criteria": { "true": "…boundary cases that count…", "false": "…boundary cases that do not…" }
    }
  },
  "rules": { "CONVENTIONS": [{ "check": "layer_bypass", "op": "gte", "value": 0.7 }] },
  "drop_first_patterns": ["^fixtures/"]
}
```

`checks` uses the `checks.json` format; a project check with a core id overrides it for that project. `rules`
maps a lane name to rules appended to it. An unknown lane, a rule on a check that does not exist or an invalid
regex in `escalation_patterns` or `drop_first_patterns` is an error (exit 4), never a silent no-op.
`escalate_to: "agent:<name>"` on a critical check hands it to that agent.

### Correcting a judgement

A verdict is wrong when a probability is wrong. Fix it in the `criteria` of the question that answered badly:
add the boundary case, with an example, to the `true` or `false` side that should absorb it. **Never** move a
threshold in `policy.json` to let one case through, and never touch `review.py`: the threshold is the cost you
accept for that error, not a knob to tune on the last diff.

## Development

```sh
CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1 claude plugin test .   # router, flow, compact, shared/flow-policy and the interface, Claude Code
claude plugin validate jev
CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1 claude -p "/plugin-types jev/types" && npx -y -p typescript@5 tsc -p jev/tsconfig.json
node --test pi/extensions/jev-compact/transcript.test.ts
npx -y -p typescript@5 tsc -p pi/tsconfig.json               # Pi extensions (paths assume a brew install of pi)
python3 jev/review/test_review.py
```

A Claude Code plugin gets exactly one hooks module, and `register` must call `on("<event>", hook)` directly:
`hooks/index.ts` wires both levels, `router.ts` and `compact.ts` export only handlers.

## Turning it off

Claude Code: `/plugin uninstall lexi@lexi`, or drop `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS` from the project settings and your shell.
Jev is required by lexi, so on Pi it stops only with the lexi package. Either runtime, one machine only: remove `TYPESAFE_API_KEY` from `.claude/settings.local.json`.
