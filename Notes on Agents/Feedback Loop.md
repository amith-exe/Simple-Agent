# Feedback Loops, Static Typing, Formatting & Testing with AI Agents

## 1. What Is a Feedback Loop & Why Does It Matter?

AI coding agents become dramatically more capable and autonomous when they have **fast, accurate, and automated feedback** about their changes. Instead of needing constant human hand-holding, a tight feedback loop lets the agent self-correct in real time.

### The Core Feedback Loop
1. **Attempt a change** (edit code, add a feature, refactor a module).
2. **Run a check** (type checker, linter, formatter, compiler, or test suite).
3. **Inspect the results** (read exact error messages, line numbers, or failing assertions).
4. **Repeat** until all checks pass cleanly.

### What Great Feedback Loops Accomplish
* **Catch mistakes early:** Stop bad assumptions or broken contracts before the agent builds additional code on top of them.
* **Provide actionable diagnostics:** Give the agent concrete errors (such as a type mismatch or failing assertion) so it fixes root causes rather than guessing.

### Examples of Automated Checks
* **Type checkers** (e.g., `ty`, `mypy`, `tsc`, Rust compiler)
* **Linters** (e.g., `ruff check`, `eslint`)
* **Formatters** (e.g., `ruff format`, `oxfmt`, `gofmt`)
* **Unit, integration, and end-to-end tests** (e.g., `pytest`, `go test`, `bun test`)

---

## 2. Static Typing as an Agent Guardrail

Static analysis acts as an immediate safety net during agentic coding. Before code even reaches runtime execution, a type checker can catch:
* Passing arguments of the wrong type or count to a function.
* Returning an unexpected type from a helper or handler.
* Accessing non-existent attributes/fields or mistyping dictionary/object keys.
* Breaking shared interfaces, protocols, or data contracts across modules.

### Why Static Types Save Tokens and Time
Without static type feedback, an agent can spread an invalid assumption across multiple files and burn tokens debugging symptoms later. Fast type checks pinpoint contract mismatches immediately so the agent can fix them on the spot.

### Practical Example: Tightening a Function Signature with Immutable Types
Suppose a shared internal interface previously accepted a mutable `list[Any]` of arguments, allowing callers or handlers to mutate the collection unexpectedly. Tightening the parameter type to a `tuple` (or `Sequence`) lets the static type checker immediately flag any code that tries to `.append()`, `.pop()`, or reassign items in place—forcing the agent to fix callers cleanly while preserving runtime behavior.

---

## 3. Automatic Formatting in the Agent Workflow

Without a deterministic code formatter, an agent can spend extra reasoning and tokens worrying about indentation, line wrapping, quote style, or trailing commas—and still produce inconsistent formatting across files.

### Common Formatters by Ecosystem
* **Python:** `ruff` (`ruff format`, `ruff check`)
* **JavaScript / TypeScript / Web / Markdown:** `oxfmt` (or Prettier / Biome)
* **Go:** `gofmt`

### Workflow Best Practices
* **Run formatting as a final step:** Let the agent focus on logic and tests first, then run the formatter (and re-verify formatting checks) once the code changes are in place.
* **Codify it in `AGENTS.md`:** Document the exact format and lint commands in `AGENTS.md` so the agent runs them consistently without needing repeated reminders in every prompt.

### Practical Example: Formatting After Adding Feature & Test Code
When adding a new string-joining feature or writing a new test module (such as testing empty strings, multi-byte Unicode text, or emojis), the agent writes the implementation and test cases first, then runs the formatter at the end so whitespace, imports, and line lengths match repository standards automatically.

---

## 4. Tests: Verifying Behavior & Catching Regressions

Linters and type checkers verify **structural and type validity**; **tests** verify **behavioral correctness**.

### Two Main Test Categories
* **Unit tests:** Fast, focused checks on individual functions, edge cases, or components.
* **Integration / end-to-end tests:** Broader checks verifying multiple modules or full workflows working together.

### Red-Green Loop (Reproduce Before Fixing)
When hunting a bug—especially if an agent keeps "fixing" one issue while introducing another—a strong test loop helps the agent isolate the exact failure:
1. Add a targeted test that reproduces the broken behavior.
2. Run the test suite and confirm the test **fails** for the expected reason.
3. Fix the underlying logic in the implementation.
4. Re-run the tests to confirm the new test passes and no existing tests regressed.

### Practical Example: Loop Boundary & Short-Circuit Behavior
Consider a loop construct whose condition is already false on entry (`condition == false`). A proper test asserts that the loop body executes **zero times** and produces no output. Writing that failing test first proves the bug exists, fixing the loop guard resolves it, and re-running the test suite confirms the fix holds.

---

## 5. AI Test Economics & Deciding Which Tests to Keep

Because AI makes writing tests much faster and cheaper, it is easier to add thorough, targeted test coverage—especially for undertested logic. However, **cheap to generate does not mean every test belongs in the repository forever**.

### Guidelines for High-Signal Tests
* **Favor behavior over trivia:** Write tests that verify meaningful contracts and edge cases rather than bloating the repo with redundant, brittle tests just to chase a coverage percentage.

### Should You Keep or Discard AI-Generated Tests?
* **Keep tests for stable, long-lived behavior:** If a capability or invariant is core to the system and unlikely to change soon (for example, parsing a core data format, enforcing auth/permission boundaries, or extracting structured fields from a document), **keep the test** as a regression guard.
* **Discard temporary or volatile tests after validation:** If a test checks rapidly evolving copy, experimental UI wording, or product/marketing messaging that is likely to be rewritten soon (for example, a temporary onboarding welcome string during A/B experimentation), **discard the test** once it has validated your change so you don't pay ongoing maintenance cost updating brittle assertions later.
