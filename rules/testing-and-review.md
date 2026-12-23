# Testing and review integrity

The through-line: real bugs are found by **executing** the actual input through the actual path. Misses come from reasoning about code. And a test that passes without exercising what it claims agrees with its author every time.

## Default proof is light

While you build and in review rounds, run **only the test files the change touches plus the new tests, and one review**. The full suite runs when the user asks for it. When it did not run, say so in one line. When a change needs it (shared code that many places use, a risky release), recommend it with the reason and wait.

Give every plan step a size, and let the size cap the work:

- **Normal** (the default). Tests for the main path a user hits and for the reported bug, at most three new tests per step. The proof is one thing: the new test fails on the old code and passes on the new. An edge case nobody has hit gets no test; it goes to the to-do list in one line.
- **Risky.** Only when the change can lose data, leak private data or secrets, get money wrong, touch production or live services, kill or signal processes, or give a silently wrong result a user would act on.

For a risky step, prove a new test by hand: break **each** behaviour it claims, one at a time, and watch it go red. Break it toward every wrong outcome the property it guards rules out, not only the one its name suggests (a refusal broken into an accept, not only into a warning), and in every mode its name covers. Reverting the whole change at once proves only that the feature is gone.

A mutation run, frozen test lists and extra reviewers are for a run the user asked for.

**When a whole plan is done, recommend where a full test run matters:** what to run, what the light runs could not see, and roughly how long it takes. If nothing needs one, say so in one line. The user picks.

## What makes a test real

- **Watch it fail first.** A test you never saw go red may be testing nothing.
- **Enter where production enters.** A test that calls a helper directly can pass while the real entry point never reaches that helper. Name the caller production uses and make at least one test go through it.
- **Assert the result, not the decision.** "A change was queued" is not "the change was delivered". Check the output the user would see.
- **A fixture must not read shipped config.** If the fixture would have to change when the product reaches a state it is designed to reach, it is bound to today's release, not to the contract. Build the fixture's own data.
- **A test that goes red when you fix a bug may have been asserting the bug.** Move it onto an input that really has the property it names, and keep a contrast case for the new behaviour. Never just relax the assertion.
- **A new test must fail, never crash, when the feature is absent.** A crash can end the file and silently skip every test after it.
- **A timed test must not pass because time ran out.** Test the logic with a long deadline or a controlled clock; keep one separate real-time test for the budget itself.

## Checks that cannot fail

A check built on `grep` or a filter can match nothing and print an empty result, which looks exactly like "clean".

- **Give every verification loop a control row whose answer you already know.** If the control prints nothing, the checker is broken, not the code.
- **Prove it both ways.** One control shows the check catches a real positive; another shows it ignores the decoy.
- **Strip colour codes** from tool output before matching it.
- **A count is not a scope.** Print the list you measured, not only the total.

## Mutation and contrast

When the change is in the risky class above:

- Break each guard on purpose and confirm a **named** test goes red. A guard no test catches is unproven.
- A survivor can mean the guard is dead, or that a later check masks it. Add a case only that guard can catch; never weaken an assertion to get a kill.
- Run mutations in a throwaway copy, never in the working tree.

## Reviews

- **A reviewer's verdict is information for the user, not an instruction.** Bring the findings to the user and let them choose what to fix.
- **Re-review the fix commit of a risky fix.** A fix round writes new code, and new code is a first draft. A normal fix is proven by its test, and the branch gets one review.
- **Two review rounds at most.** After the second, what is still open and not risky becomes a line on the to-do list. A risky finding still open goes to the user as a decision.
- **Reproduce a finding by running it before fixing it.** A finding you cannot reproduce may be wrong.
- **Every review also asks what change is missing.** Does each production caller send every new field or flag? A test that passes it by hand proves nothing. And when a prompt or handler was edited, how many of its siblings changed: N of M.
