---
model: opus
name: tdd
description: Test-driven development with the red-green-refactor loop, using vertical tracer-bullet slices (one failing test, then the minimal code to pass, repeat). Use this whenever you are about to build a non-trivial feature or fix a bug and want it covered by tests, even if the user does not say "TDD" by name, as well as when they mention TDD, "red-green-refactor", "test-first", or writing a failing test before the code. For a bug fix, the first red test reproduces the bug. Not for adding tests to already-finished code with no build loop, and not for merely running or reviewing an existing test suite.
---

# Test-Driven Development

<!-- Based on the Matt Pocock skills set (https://github.com/mattpocock). -->

## Philosophy

**Core principle**: Tests should verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't.

**Good tests** are integration-style: they exercise real code paths through public APIs. They describe _what_ the system does, not _how_ it does it. A good test reads like a specification - "user can checkout with valid cart" tells you exactly what capability exists. These tests survive refactors because they don't care about internal structure.

**Bad tests** are coupled to implementation. They mock internal collaborators, test private methods, or verify through external means (like querying a database directly instead of using the interface). The warning sign: your test breaks when you refactor, but behavior hasn't changed. If you rename an internal function and tests fail, those tests were testing implementation, not behavior.

See [tests.md](tests.md) for examples, edge cases and techniques, and [mocking.md](mocking.md) for mocking guidelines.

## Anti-Pattern: Horizontal Slices

**DO NOT write all tests first, then all implementation.** This is "horizontal slicing" - treating RED as "write all tests" and GREEN as "write all code."

This produces **crap tests**:

- Tests written in bulk test _imagined_ behavior, not _actual_ behavior
- You end up testing the _shape_ of things (data structures, function signatures) rather than user-facing behavior
- Tests become insensitive to real changes - they pass when behavior breaks, fail when behavior is fine
- You outrun your headlights, committing to test structure before understanding the implementation

**Correct approach**: Vertical slices via tracer bullets. One test → one implementation → repeat. Each test responds to what you learned from the previous cycle. Because you just wrote the code, you know exactly what behavior matters and how to verify it.

```
WRONG (horizontal):
  RED:   test1, test2, test3, test4, test5
  GREEN: impl1, impl2, impl3, impl4, impl5

RIGHT (vertical):
  RED→GREEN: test1→impl1
  RED→GREEN: test2→impl2
  RED→GREEN: test3→impl3
  ...
```

## Workflow

### 1. Planning

When exploring the codebase, use the project's domain glossary so that test names and interface vocabulary match the project's language, and respect ADRs in the area you're touching.

### Find the spec that belongs to your initiative

A repo hosts more than one initiative over its life. The first writes `REQUIREMENTS.md`
and `SPEC.md` at the repo root, and a later one writes its own under
`docs/<initiative>/`. So the copy at the root is not always the one you want, and
grounding on the wrong initiative's spec produces work that is internally consistent
and aimed at the wrong system, which review does not catch.

Say which initiative this work is for, then resolve the file instead of assuming the
root copy:

1. List the candidates: the repo root copy, every `docs/*/` copy, and any other
   location this skill already tells you to check.
2. Read the `Initiative` field of each. That field decides, never the directory name,
   which is a slug somebody chose and can be stale or wrong.
3. Exactly one names your initiative: use it, and say which path you used.
4. None names it: STOP and tell the user what you found and where. Do not fall back to
   the root copy.
5. More than one names it: STOP and name every path. Two files claiming one initiative
   is a thing to report, not to settle by picking one.
6. A candidate carries no `Initiative` field: say so. Where it is the only candidate you
   may use it, and you must say you read a spec with no recorded owner.

When the user hands you an explicit path, use that path. Check its `Initiative` field
the same way, and on a mismatch stop and say whether a file for your initiative sits
somewhere else.

Tests written against another initiative's contract pass, and pin the wrong behavior.

Before writing any code:

- [ ] Confirm with user what interface changes are needed
- [ ] Confirm with user which behaviors to test (prioritize)
- [ ] Identify opportunities for [deep modules](deep-modules.md) (small interface, deep implementation)
- [ ] Design interfaces for [testability](interface-design.md)
- [ ] List the behaviors to test (not implementation steps)
- [ ] Get user approval on the plan

Ask: "What should the public interface look like? Which behaviors are most important to test?"

**You can't test everything.** Confirm with the user exactly which behaviors matter most. Focus testing effort on critical paths and complex logic, not every possible edge case.

### 2. Tracer Bullet

Write ONE test that confirms ONE thing about the system:

```
RED:   Write test for first behavior → test fails
GREEN: Write minimal code to pass → test passes
```

This is your tracer bullet - proves the path works end-to-end.

For a bug fix, the first RED is a test that reproduces the bug **with the ORIGINAL input that showed it**: the captured request, the real row, the real file, the exact command. Not a cleaned-up version you wrote from memory of the bug. Say in the test where that input came from (a one-line comment: the log, the ticket, the user's message, the date). A test built on invented input is written by the same mind as the fix, so the two agree with each other and neither has met the case that failed.

**When the original input cannot be used** (private data the session may not read, a live system, a file only the reporter has), build a stand-in and prove it IS the reported case before writing the fix: run the stand-in through the real code path and compare, by command and side by side, every observable the report shows (a length, a count, a kind, a place, the message). A stand-in that does not give the reported numbers is a different bug, however close it looks. Paste the report's line into the test's comment as the source.

For a new feature, at least one test uses a REAL sample of what the feature will receive (a row from the real data, a file a user actually sent, a captured response), again with a line saying where it came from. The rest can be small made-up cases.

The EXPECTED answer on a real sample must come from the sample, never from the code under test. Read it off the input by hand, or work it out by a route the code does not use, BEFORE you run the code on it. A number copied from the code's own output pins whatever the code does, bug included: a test-file counter's "real repo" check once expected 0 because the counter said 0, while the repo held two test modules the counter could not see.

Confirm the RED fails for the right reason: **an assertion about the behavior failed.** A missing test file, zero tests found, an import or syntax error, an unavailable service or a missing credential is a setup failure, not a RED. Fix it and run again until an assertion fails. Only then touch the fix, so you know the test is really pinning the behavior you're about to correct.

### 3. Incremental Loop

For each remaining behavior:

```
RED:   Write next test → fails
GREEN: Minimal code to pass → passes
```

Rules:

- One test at a time
- Only enough code to pass current test
- Don't anticipate future tests
- Keep tests focused on observable behavior
- Add tests with Edit/Write, never by shell redirection (`cat >>`, `tee -a`): a
  shell-appended test can land after a `__main__` runner and silently never run

**When the test's subject is an ORDER, a RANK, a PICK, a REFUSAL, or any BOUND, LIMIT,
BUDGET or CAP with a numeric expected value, name the wrong implementations BEFORE choosing
the fixture.** These subjects share a trap the other rules here do not catch: the fixture
can make the rule under test and the obvious wrong rule give the SAME answer, and the test
then passes with the rule deleted. It is invisible to reading and to every checklist item
above, and it recurred again and again on a real project, some of those times inside
sessions where the rule was quoted in the project's own notes.

**A BOUND needs the same care, and a defect once walked straight through without it.** A
wait budget belonging to a BATCH was implemented per PERSON, and its test asserted
`sum(slept) == 9144 * 3 * len(results)`, putting the corpus size in the expected value so
the assertion agreed with the defect. Two candidate rules give 27,432 and 164,592 on a
six-row fixture and both look plausible on the two-row fixture that was already lying
around. **For a bound, the fixture needs MORE ROWS THAN THE BOUND**, or the right and wrong
rules agree by arithmetic rather than by correctness.

Three steps, and the first is the one that gets skipped:

1. Write down the candidate rules: the one under test, plus each wrong implementation a
   reader could reasonably expect. Four is common for a ranking.
2. Pick ONE fixture that answers differently under every one of them. If no such fixture
   exists, the fixture is wrong, not the assertion.
3. Put the list in the test's docstring with the answer each rule gives, so a later reader
   can re-run the check by reading it.

**A REFUSAL over several input categories is the easiest place to get step 2 wrong**: a
filter that keeps only the strongest match and drops the rest. Test the refusal with the
NEAR MISS, the strongest category that must still be refused, never the weakest. A total
stranger is refused by the right rule AND by every plausible wrong one, so the test passes
with the rule half-deleted. And PIN the category inside the test by calling the same
classifier first (`assertEqual(classify(fixture), NEAR_MISS)`), because a fixture's name
is a belief about which category it lands in. Measured on a real project: a test named
"a NAME match is dropped" used an organisation name that scored NONE, so an
implementation keeping NAME matches passed it; a reviewer caught it, and the fix was one
subtest per category, each pinned.

The tell that you skipped step 1: you can state what the test expects but not what a wrong
implementation would return.

### 4. Refactor

After all tests pass, look for [refactor candidates](refactoring.md):

- [ ] Extract duplication
- [ ] Deepen modules (move complexity behind simple interfaces)
- [ ] Apply SOLID principles where natural
- [ ] Consider what new code reveals about existing code
- [ ] Run tests after each refactor step

**Never refactor while RED.** Get to GREEN first.

## Checklist Per Cycle

```
[ ] Test describes behavior, not implementation
[ ] Test uses public interface only
[ ] Test would survive internal refactor
[ ] Code is minimal for this test
[ ] No speculative features added
[ ] The printed suite total increased by 1 after GREEN (read the number)
[ ] Gate/guard change: mutation check done (break the guard, exactly this test fails, restore). Derive the LIST from the diff, not from memory: a set assembled from the fixes you remember making covers the lines you were already thinking about, which are the least likely to be wrong
[ ] Negative test: contrast assertion present (gate un-armed gives the opposite outcome)
[ ] Ordering/ranking/pick/refusal test, OR any bound/limit/budget/cap with a numeric expected value: the candidate rules are listed in the docstring, and the fixture answers DIFFERENTLY under each one. Mutate to each wrong rule, not only to "rule deleted". For a bound, the fixture has MORE rows than the bound, and the corpus size never appears in the expected value. For a refusal over several categories, the fixture is the NEAR MISS and its category is pinned by calling the classifier in the test
[ ] Test sits above any __main__ runner, and is registered if the file uses a hand list
```

## Handoff

When all slices are green, refactored, and committed, hand the branch off for review (against REQUIREMENTS.md / SPEC.md / the issue it implements, when those exist), then open a pull request or checkpoint per your team's process. Keep the test suite green through both.
