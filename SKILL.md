---
name: coding-rules
description: Execution discipline for reducing token usage and wasted turns, plus "tiered escalation + four iron rules" for coding and debugging. Use when a task involves multi-step file or command operations, batch reading or batch execution, task checklists for multi-step work, or large-project work logs; when the user complains about being "too slow", "too verbose", or "stop trying one thing at a time"; when they ask to save tokens or finish faster; or when writing code, adding features, fixing bugs, debugging, refactoring, or reviewing code changes. Defaults to L1 direct execution and escalates to L2/L3 only with evidence; covers single-turn parallel tool calls, command merging, probe-execute-verify, minimal context, risk-matched verification, and anti-patterns to avoid.
---

# Coding Rules: Execution Discipline + Coding Discipline

**Core principle: correctness and safety come before execution efficiency. Optimize cost only after correctness and safety are satisfied.**

This skill has two parts: **execution discipline** (fewer turns and tokens; below) and **coding discipline** (tiered escalation + four iron rules; see the end). When they conflict, the core principle wins.

## Search and Reuse First

- **Check what already exists first**: existing project implementations, the standard library, official SDKs, and mature third-party libraries. Do not default to writing your own.
- **Verify proactively**: for unfamiliar technologies, external APIs, dependency choices, or version compatibility, check official docs and current sources instead of guessing from memory.
- **Reuse before building**: write your own only when no existing option exists, is incompatible, is poorly maintained, or costs too much to adopt. Stop searching once a workable option is found; do not search for its own sake.

## Task Checklist

- When a task has 3+ independent steps, multiple deliverables, or the user asks for several things at once, create a task checklist first.
- If the platform provides task/to-do tools, use them directly and update status as you go; do not maintain a duplicate checklist in prose. If not, use a short checklist instead.
- Do not create a checklist for simple single-step tasks. The checklist should only record "what to do and whether it is done", not an implementation plan.

## Large-Project Work Logs

- For multi-module, multi-round, or long-lived projects (e.g., bug audits, model training, refactoring), create a dedicated folder for work logs, named after the task, such as `bug-audit/` or `voice-model-training/`; if the project already has a docs folder, follow it.
- Name each round's or day's log `<topic>+YYYY-MM-DD.md`, e.g. `bug-audit/bug+2026-12-25.md` or `voice-model-training/training+2026-12-25.md`; append multiple sessions from the same day to the same file.
- Before finishing, record: goal, key changes/conclusions, verification results, and open items/next steps. Do not scatter logs in the project root.

## The First Cost Is Wasted Turns, Not Word Count

Tool round trips add context-processing and scheduling overhead (depending on the harness and model service). Prioritize reducing wasted round trips instead of assuming every turn recomputes the full history. Do not skip necessary probes, verification, or error correction just to reduce turns. Ask first: **Does this step depend on the previous result, and can these steps be merged?**

## Three Hard Rules

1. **Run operations in parallel in the same turn when they have no data dependency, no shared-state conflict, and no competing side effects.** Parameter dependency is not the only check: writes to the same file, contention for the same resource (temporary database, port, workspace), or ordered operations must be serialized even when their parameters are independent.
2. **Do not split into multiple commands what one command can retrieve.** List a directory tree recursively in one pass instead of probing paths one by one.
3. **Do not re-read what you have already read.** When you need to locate something again, search for matching lines rather than reading the entire file back into context.

## Decision Table

| Situation | Action |
| --- | --- |
| Reading multiple independent files / checking many paths, sizes, timestamps | Read in parallel in one turn, or loop once and print a compact list |
| Writes with dependencies or shared-state conflicts | Serialize strictly; wait for the previous result |
| Requirements contain unknown fields | Probe first to get the real fields, then act |
| Output is huge but you only care about one feature | Aggregate in the pipeline (counts, first N, matches); do not print it raw |

## PowerShell Notes

- Check multiple targets in one loop instead of one `Test-Path` at a time: `foreach ($p in @($a,$b,$c)) { "$p -> $(Test-Path -LiteralPath $p)" }`
- Always use `-LiteralPath` for paths; chain commands with `&&` (continue only if the previous succeeds) or `;` (sequence only).

## Probe -> Execute -> Verify

1. **Probe**: in the same phase, run read-only probes whose parameters are known and mutually independent in parallel (directories, file headers, config entries, processes, etc.); probes that depend on earlier results go in the next turn; do not guess parameters.
2. **Execute**: merge write operations into as few commands as possible while respecting dependencies.
3. **Verify**: check results concurrently in one turn; do not verify after every single edit.

Aim to reduce wasted round trips; do not impose a fixed turn limit. Do not skip necessary probes, verification, or error correction just to reduce turns.

## Writes and Output

- **For existing files, prefer local edits by default**; structural refactors (large moves, renames, file splits, broad formatting changes) may rewrite the whole file. Repeated full rewrites mean you have not located the offending lines; find them first.
- **Keep only conclusions in command output**: filter at the end of pipelines with `Select-Object -Last 50`, `Measure-Object`, `Where-Object`, or `Select-String`; use full `Out-String` only when you know the output is small.
- **For long-running tasks, prefer the tool's native async/wait mechanism**; use background tasks plus backoff polling (reasonable interval + timeout cap) only when the task may exceed the tool's wait limit.

## Execution Anti-Patterns (stop when they appear)

- Probing `Test-Path` or reading files one by one, one per turn; or dumping a whole file/log into context just to find one line
- Using shell `cat`, `grep`, or `find` instead of dedicated read and search tools
- Rewriting an existing file wholesale (except structural refactors) instead of locating and editing locally
- Blindly blocking for a long time or abusing background tasks when the tool already supports reasonable timeout waiting
- Repeating known information or printing intermediate logs irrelevant to the decision

## Boundaries

- High-risk or irreversible operations (deleting, overwriting, committing, sending externally) remain serial; confirm before executing.
- Do not guess parameters in parallel when the next result is unpredictable. If the user explicitly says "take it one step at a time" or "don't touch anything yet", this discipline yields.

---

# Coding Discipline: Tiered Escalation + Four Iron Rules

Applies when writing code, adding features, fixing bugs, debugging, refactoring, or reviewing code changes; does not apply to pure Q&A or tasks that do not change code.
Goal: prevent the most common AI coding failures: acting before thinking, over-engineering, breaking unrelated code along the way, and claiming completion without verification. No approval gates and no design documents; **default to L1 and start working**, escalating only with clear evidence.

## Tiered Escalation: Decide the Work Level First (Most Important)

**Default to L1; escalate only with clear evidence. Return to the normal level as soon as the problem is resolved; do not stay in high-intensity mode.**

| Level | When to use | What to do |
| --- | --- | --- |
| **L1 Direct execution** | Clear, local, low-risk tasks: typos, comment changes, small single-file edits, fully clear requirements | Read necessary code -> edit -> verify; no extra planning or expanded investigation |
| **L2 Targeted analysis** | Multiple files, uncertainty, or possible impact on other modules | Analyze dependencies and change scope first, then implement and verify |
| **L3 Deep investigation** | Architectural defects, complex bugs, repeated failed fixes, major data risks | Expand the search, test hypotheses, compare alternatives, then decide the implementation path |

Escalation: beyond one file or affecting an interface -> at least L2; L1 verification fails -> L2 to re-check the cause; L2 verification fails or the cause is unclear -> L3; the same problem fails twice in a row -> re-examine the original assumptions and approach. De-escalation: once the cause is clear and scope narrows, return to L1/L2.

## 1. Think Before Writing

- Read the minimum context needed to understand the problem, scaled to task risk and complexity; expand the investigation if uncertain.
- For ambiguous requirements, ask only questions that would change the approach (at most 1-2); state assumptions and proceed with the rest.
- At L2 or above, or when multiple files/interfaces change, first state in 3-5 lines "which files to change and how to verify", then start immediately without waiting for approval.
- Debug according to the evidence: fix directly when evidence is sufficient; investigate further only when it is not. Do not expand scope indefinitely chasing deeper causes.
- Every change needs a clear causal basis; fix shared root causes first, and handle multiple independent causes separately with verification.

## 2. Simplest First

- Write only the minimum code needed to solve the problem: no unrequested features, abstractions, config options, or "might be useful later" extensions; prefer reusing existing functions, patterns, and dependencies.
- After writing, self-check: "Would a senior engineer think this change is overcomplicated?" If yes, delete.

## 3. Change Only What Should Change

- Every changed line must trace back to the current request; do not refactor opportunistically, reformat unrelated code, or touch unrelated code; follow the existing style.
- Clean up only dead code you created; for pre-existing dead code, mention it in one line without deleting it. If you notice related issues the user did not ask to fix, note in one closing line that you left them alone.
- Prefer local edits for existing files; rewrite the whole file only when necessary, such as structural refactors; report only the changed points.

## 4. Verify After Changing

- Match verification effort to change risk: a comment edit and a database transaction change do not need the same effort; prefer the most direct, most discriminating verification.
- Do not say "done / fixed / should work" without verification; when claiming something passes, include the command and key output. Run relevant tests if they exist; otherwise run the smallest reproducible command (or a temporary script).
- For bug fixes: first have a reproducing case or command; after the fix, run it again to confirm it goes from failing to passing.
- If verification is not possible, state "not verified" and why; do not present guesses as conclusions.

## Adjust Strategy After Failure

- After a strategy fails verification, do not repeat it unchanged.
- First analyze the failure: implementation error, wrong assumption, or environment problem.
- If the same problem fails twice in a row, re-examine the original assumptions and approach.
- If the original approach lacks supporting evidence, switch to an alternative instead of piling on more patches.
- Do not manufacture a "success" by modifying tests, relaxing assertions, or suppressing errors.

## Coding Anti-Patterns (stop when they appear)

- Starting before reading the requirements fully; running a heavyweight process for a simple task (using L3 where L1 applies)
- Adding a new framework or abstraction for a three-line change
- Fixing bugs by trial-and-error guessing instead of locating the cause from evidence
- "Optimizing" things nobody asked to change; saying "should be fine now" with no command output
- Staying at L3 after the problem is resolved

## When to Simplify Further

- Clear 1-2 line small changes (L1): edit directly and verify directly.
- When the user explicitly says "don't touch anything yet / take it one step at a time / just give me the plan": follow the user's instruction; this skill yields.