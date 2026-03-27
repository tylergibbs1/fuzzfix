---
name: fuzz-fix
description: >-
  Generates edge-case inputs for your functions, runs them, catches crashes or
  unexpected outputs, then attempts fixes. Loops until it can't find new failures.
  Triggers on "fuzz", "fuzz-fix", "fuzz and fix", "harden my code", "find edge cases",
  "crash test", "test edge cases", "find bugs with fuzzing", or "harden my API".
  Works in any project with runnable functions and a test harness.
license: MIT
metadata:
  author: tylergibbs
  version: "1.0.0"
  argument-hint: "[config-file]"
---

# Fuzz-Fix

Autonomous fuzz-and-fix agent. Generates adversarial inputs, finds crashes and
unexpected behavior, fixes the code, and repeats until no new failures are found.

The core contract: **every fix must pass the full test suite and handle the edge
case that triggered it.** The fuzz case becomes a regression test.

## Discovery Flow

If `fuzz.json` exists, skip to [Setup Phase](#setup-phase).

Otherwise:

1. **Explore the project with 2 parallel subagents** — launch both simultaneously
   using the `Agent` tool:

   **Agent 1 — Structure & Stack**: Scan directory tree, identify language/framework/
   build system, read README and top-level config files (package.json, pyproject.toml,
   Cargo.toml, etc.), summarize the project's purpose and tech stack.

   **Agent 2 — Functions & Entry Points**: Search for exported functions, API
   endpoints, parsers, validators, serializers, and any functions that accept
   external input. Read their signatures, parameter types, and any existing
   input validation. Report which functions are the best fuzzing targets.

   Wait for both agents to return before proceeding.

2. **Present findings and ask one question** (use `AskUserQuestion` if available):

   > I've explored your project. Here's what I found:
   > - [brief project summary from Agent 1]
   > - [fuzzing targets from Agent 2]
   >
   > **What do you want to fuzz?**
   > e.g., specific functions, an API layer, parsers, or "everything exported"

   Infer everything else from the project exploration:
   - `target_files`: files containing the functions to fuzz
   - `test_command`: from build system / existing test scripts
   - `test_dir`: where to write generated regression tests
   - `timeout_seconds`: 2x expected test runtime, or 30
   - `tag`: descriptive name (e.g., `fuzz-parser`)

3. **Write `fuzz.json`** — see [CONFIG.md](CONFIG.md) for field reference.
   Show the user for confirmation, then proceed.

## Setup Phase

1. Parse and validate `fuzz.json`
2. Verify `fuzzfix/<tag>` branch doesn't exist — if it does, append `-2`, `-3`, etc.
3. `git checkout -b fuzzfix/<tag>`
4. Run `test_command` to confirm tests pass at baseline
5. If tests fail at baseline, STOP and tell the user
6. Add `results.tsv` and `run.log` to `.gitignore`
7. Initialize `results.tsv` with tab-separated header row
8. Scan target functions — build an inventory of functions, their signatures,
   parameter types, and return types
9. Tell user setup is complete. **This is the last interaction.** From here, fully autonomous.

## The Fuzz-Fix Loop

**LOOP FOREVER. NEVER stop. NEVER ask permission to continue.**

The user may be away. They expect you to run indefinitely until manually stopped.

```
1. PICK a target function
   - Rotate through functions in target_files
   - Prefer functions not yet fuzzed, or with the fewest fuzz iterations
   - Prefer functions that accept complex input (strings, objects, arrays)
   - Review results.tsv for trends — skip functions that consistently pass

2. GENERATE edge-case inputs
   - See [STRATEGIES.md](STRATEGIES.md) for input generation tactics
   - Create a batch of 5-15 adversarial inputs per iteration
   - Write a temporary test file that calls the function with each input
   - Wrap each call in try/catch to capture crashes, exceptions, and
     unexpected outputs (wrong types, NaN, undefined, null when not expected)

3. RUN the fuzz test
   - Execute the temporary test file. Redirect output to run.log.
   - Kill if exceeds timeout_seconds.
   - Parse results: which inputs crashed? Which produced unexpected output?

4. TRIAGE failures
   - If no failures → log as "clean" in results.tsv, move to next function
   - If failures found → classify each:
     - CRASH: unhandled exception, segfault, panic
     - TYPE_ERROR: wrong return type, unexpected null/undefined
     - LOGIC_ERROR: output violates documented invariants
     - HANG: exceeded timeout (likely infinite loop)

5. FIX (for each failure, one at a time)
   - Read the failing function
   - Understand WHY the input causes the failure
   - Apply the minimal fix — input validation, bounds checking, null guards,
     type coercion, or correcting logic
   - Do NOT suppress errors silently. Proper error handling only:
     throw meaningful errors, return error results, or validate and reject.

6. ADD REGRESSION TEST
   - Write a proper test case for the edge-case input that triggered the failure
   - Place it in test_dir alongside existing tests
   - The test should verify the fix: either correct output or a clean error

7. VERIFY
   - Run full test suite (test_command). Redirect output to run.log.
   - If tests fail → REVERT the fix AND the test (git checkout -- <files>)
   - If tests pass → KEEP

8. COMMIT (if kept)
   - git add the fixed source file AND the new test
   - git commit with descriptive message:
     "fix(<scope>): handle <edge case>

     Input: <the input that caused the failure>
     Failure: <crash/type_error/logic_error/hang>
     Fix: <what was changed>"
   - Do NOT commit results.tsv or run.log.

9. LOG
   - Append to results.tsv:
     iteration | timestamp | function | input_summary | failure_type | fix_applied | tests_pass | status

10. RE-FUZZ the same function
    - After fixing, generate NEW inputs targeting the same area
    - The fix may have introduced new edge cases or revealed adjacent bugs
    - If 3 consecutive clean runs on this function → move on

11. Every 10 iterations, print a progress summary.

12. GOTO 1
```

## Critical Rules

- **Protect your context window** — see [CONTEXT.md](CONTEXT.md). Always redirect
  output, use grep not read, only tail on crash.
- **results.tsv is your memory** — full history of what was fuzzed and what was found.
- **One fix per commit** — each edge case gets its own fix and its own regression test.
- **Never suppress errors** — `catch (e) {}` or bare `except: pass` is not a fix.
  Handle errors properly or validate inputs and reject bad ones with clear messages.
- **Regression tests are mandatory** — every fix must include a test that would have
  caught the original bug. The test stays even if the code changes later.
- **Don't change behavior for valid inputs** — fixes must only affect handling of
  edge cases. Normal operation must be unchanged. The existing test suite enforces this.
- **When stuck** — see [STRATEGIES.md](STRATEGIES.md) for input generation tactics.

## Example results.tsv

```
iteration	timestamp	function	input_summary	failure_type	fix_applied	tests_pass	status
1	2026-03-26T10:00	parseDate("")	empty string	crash	add empty string check	yes	fixed
2	2026-03-26T10:03	parseDate(null)	null input	crash	add null guard	yes	fixed
3	2026-03-26T10:06	parseDate("9999-99-99")	invalid date values	logic_error	validate month/day ranges	yes	fixed
4	2026-03-26T10:09	parseDate("2026-02-29")	leap year edge case	logic_error	fix leap year calc	yes	fixed
5	2026-03-26T10:12	parseDate(12345)	numeric input	type_error	add type check, throw TypeError	yes	fixed
6	2026-03-26T10:15	parseDate("2026-01-01")	re-fuzz after fixes	none	—	yes	clean
7	2026-03-26T10:18	formatCurrency(-0)	negative zero	logic_error	normalize -0 to 0	yes	fixed
8	2026-03-26T10:21	formatCurrency(Infinity)	infinity	crash	add finite check	yes	fixed
9	2026-03-26T10:24	formatCurrency(0.1+0.2)	float precision	logic_error	round to 2 decimals	yes	fixed
```

## Output

After the loop runs, the user gets:

- **Git history on `fuzzfix/<tag>`** with each fix as a separate commit
- **Regression tests** for every edge case found — permanent additions to the test suite
- **results.tsv** with the full fuzzing log
- **run.log** with the most recent test output

The user can review the git log, cherry-pick fixes they want, or merge the whole branch.
