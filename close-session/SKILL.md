---
model: opus
name: close-session
description: End-of-session save AND cleanup. First checks that no helper agent or background command is still running or ended interrupted, and if one is, asks whether to wait for it or close now. Then makes running helper agents report what they found and records how to restart any stopped work, so the next session resumes from that point. Runs the whole of /save-context by reading that skill's own file, never a copy of it, then cleans up the shells, dev servers, and background agents/tasks this session spawned, sorts this session's scratch into rules, to-dos and files for approval before emptying it, and offers to run salvage-session-archives when other sessions left leftovers. Does NOT close the Terminal window. Use when the user says "this thread is done", "close this session", "end session", "end of session", "save and close", "wrap up and exit", "we're done, close this", or any variant signaling "save context and tidy up this session". For save-only without cleanup, use /save-context instead.
disable-model-invocation: false
---

# Close Session: save context, then clean up the session's resources

First it checks that no helper agent or background command is still running, and asks the user to wait or close now if one is. Then three stages: make any running helpers report what they found and record how to restart the stopped work, do everything `/save-context` does (CLAUDE.md + MEMORY.md updates), then tear down anything THIS session started (background shells, dev servers, background agents / tasks). It does NOT close the Terminal window. That behavior was removed (a global flag could close the wrong window, especially from a detached/background session).

## Steps

### 0. Check that no background work is still running (BEFORE anything else)

A close should end a session whose work is done, not cut it off. So before step 1,
check that every helper agent has finished, every background command has ended
without interruption, and every reply this session is waiting for has arrived.

Find what is still running:
- **Helper agents**: call `ListAgents` (load it with ToolSearch if deferred) and count
  every row marked `running`. A completion notice alone is not proof: an agent that
  was sent a message after its notice wakes again.
- **Background commands**: every `run_in_background` command this session started
  needs its completion notice. One without a notice is still running.
- **Waits**: a `Monitor`, a deploy wait, or a review that has not reported yet.

Add one thing on top of that check: **a background command that ended INTERRUPTED
counts too.** Its notice says killed, stopped or timed out, or it exited with a
signal status (130, 137, 143), or its output stops mid-way. Its work did not finish,
so the session never got the result it was waiting for. Work that belongs to another
session is mentioned but never counted.

**When everything finished cleanly:** say so in one line and go to step 1.

**When anything is still running, or ended interrupted:** do NOT start step 1. Tell
the user in plain words what is still going (one line each: what it is, how long it
has run) and what ended interrupted, then ask with `AskUserQuestion`:

1. **Wait (Recommended)**: end the turn and do nothing else. Each finish notice wakes
   the session. When the last one arrives, run this check again; once it is clean,
   carry on with the close from step 1 without asking again.
2. **Close now**: go on to step 1, which makes running helpers report what they found
   and records how to restart what gets stopped.

When the only problem is an interrupted command (nothing is running), waiting cannot
fix it, so offer **Re-run it, then close** in place of Wait. On Close now, its line
goes into step 1's `Stopped work` list with its restart command.

### 1. Stop the running work and keep what it found (BEFORE the save)

This step runs only after step 0 came back clean or the user chose **Close now**.

The save reads the conversation, and the cleanup below kills what is still running.
So a helper agent that is halfway through, and has not reported yet, loses
everything it found unless it reports first. This step makes it report, and it
records how to restart each piece of stopped work, so the next session can carry on
from the exact point this one stopped.

- **Helper agents still running** (`ListAgents`, rows marked `running`): send each
  one a message, all in one go, telling it to stop work now and reply with what it
  has found so far, what it was about to do next, and any file it wrote. Wait for the
  replies; each one wakes you when it arrives. An agent that does not answer within
  a few minutes gets stopped with `TaskStop`. Record its original task as LOST, so the
  next session re-runs it rather than assuming it finished.
- **Background commands still running** (test runs, pollers, long scripts): read
  their output so far and note the exact command that started them and the folder it
  ran in. Do not stop them yet; step 3 does that after the save succeeds.
- **Write it down where the save will find it.** Put a short `Stopped work` list in
  the conversation: one line per item, with what it was doing, what it found, and the
  restart command. A report longer than a few lines goes to a file in
  `~/.claude/projects/<project>/` (`stopped_work_<YYYY-MM-DD>.md`), and the list
  points at it.

**When this step stopped anything, the save's next-session pin must lead with it:**
"do this next" is resuming the stopped work, with its restart command, ahead of any
other next step. The save writes the pin in its own format; this rule only decides
what the pin names first. When nothing was running, say so in one line and go on.

### 2. Run `/save-context` in full

Read `~/.claude/skills/save-context/SKILL.md` and execute **every** step in it, in
order, following that file rather than any summary of it. Do not count its steps
here and do not name them: that file owns its own shape and changes without
telling this one.

**Do NOT restate those steps here, and do not re-run any of them below.** This file
used to carry an inline copy of four of them under the words "execute every step
verbatim". Save-context then grew and the copy silently described half the
skill, while this file separately repeated the TODO capture, the pin and the board
sync as a second step of its own, so a close ran them twice and read the older wording for the
rest. One owner per rule: save-context owns the whole save, and this file owns only
what a close adds on top of it.

If any part of the save fails, surface the error and STOP. Do not clean up.

### 3. Clean up session-spawned resources (ONLY after the save succeeds)
Tear down anything THIS session started, so nothing keeps running after the thread ends. Be conservative: only kill processes/jobs this session is responsible for, never unrelated user processes.

- **Background dev servers / app processes** this session launched (e.g. `manage.py runserver`, `npm run dev`, `vite`, a watch process). Identify them by the port/command you started, confirm they match what you launched, then stop them (`kill <pid>`).
- **Background Bash jobs** still running from this session (pollers, `tail -f`, monitors). Stop them.
- **Background agents / tasks** this session spawned that are still active, which after step 1 should only be ones that ignored the stop message. Find them with `ListAgents` (rows marked `running`), not from completion notices: an agent wakes again on a message queued to it after its notice.
- **This session's scratch: salvage it, then empty it.** Scratch in `$CLAUDE_JOB_DIR/tmp`
  (and the project's `.scratch/` if it has one) is not cleaned up automatically: Claude
  Code does not track the files a session makes, so it piles up. This is the best moment
  to sort it, because the session still knows what each file was for:
  1. List it. Skip re-derivable items (clones, build output, caches).
  2. Sort everything else into the three buckets `salvage-session-archives` uses (a rule
     for CLAUDE.md, a to-do for TODO.md, or its own file in `~/.claude/projects/<project>/`).
     Read that skill's steps 6 and 7 for the review and the write; do it inline, with no
     subagent, since this session already knows the material.
  3. Show the sorted list and get one approval with `AskUserQuestion`, write what was
     approved, then empty the scratch. Nothing durable found: say so in one line and empty it.
- **Leftovers from OTHER sessions** (crashes, `/clear`, sessions that never closed): count
  this project's transcripts and scratch folders that `salvage-session-archives` step 2
  would find. None: say so in one line. Any: report the count and oldest date, then ask
  with `AskUserQuestion`: **Salvage now** (run that skill in full, passing the project name)
  or **Later** (add a to-do to salvage them, via the `todo` skill). Never mine them here.

**A COMMAND PATTERN MATCHES OTHER SESSIONS' WORK, so identify a process by its JOB
ID and not by what it is running.** On a real project, a close searched for its own
finished background work by tool name, and the search returned a LIVE reviewer that
belonged to another session, on a different repository, minutes into its run. Killing
it would have destroyed that session's review with no sign of what happened. Parallel
sessions run the same tools, so the tool name is the one thing that cannot tell them apart.

The check is free, because a backgrounded command carries its own job directory in
its command line: compare that against `$CLAUDE_JOB_DIR`. A process whose path names
a different job id is not yours, however exactly its command matches what you ran.
When the command line carries no job id at all, that is the "unsure" case above:
leave it and say so.

If you're unsure whether a process belongs to this session, leave it and say so in the report rather than risk killing something the user needs.

### 4. Sweep stale background jobs (cross-session hygiene)

Unlike the step above, this one is not about THIS session. A background job whose session ended without a terminal signal rests in state `blocked` forever and nothing expires it. That state is what the startup page shows as "Needs input", so it accumulates and competes with `TODO.md`, which is the list the user actually works from. On a real setup, dozens of jobs piled up over two months, and exactly ONE held a live uncaptured action.

Report it every time. The script only reports; removing a job is the user's own step:

    python3 ~/.claude/skills/close-session/prune_stale_jobs.py

It reads `claude agents --json` and lists background sessions in `blocked` that started 14 or more days ago, one line each, followed by a `claude rm <id>` line per session. It never deletes anything. When it lists sessions:

- **Read them before anyone removes one.** The 14-day window keeps a job the user was blocked on last week out of the list, but an older one can still hold a real pending ask, a drafted message, or a question no TODO ever captured. Open it in the agent view (`claude agents`) and read its last message.
- **Capture anything real into the project's `TODO.md` FIRST** (via the `todo` skill), and save any drafted artifact into the project data dir so it does not die with the job.
- Then hand over the `claude rm <id>` lines for the ones that are safe to remove, or say to press Ctrl+X twice on them in the agent view. Do not run them yourself: removing a session discards its content.

### 5. Final assistant message

Save-context has already reported what it saved. **Add to that report rather than repeating it:** what step 0 found running and what the user chose, what step 1 stopped and where its findings went (or "nothing was running"), what was cleaned up, and the old-sessions line. Then close with one short confirmation, e.g.:

> Context saved (CLAUDE.md + 1 memory). Added 3 open items to TODO.md (2 Active, 1 Parked). Stopped the dev server on :8002 and the background poll job. This session is wrapped up (also ran close-session), you can close the window whenever.

**Name the close in that line, every time.** Because this skill ran, the confirmation says "This session is wrapped up (also ran close-session)", and any "Session saved" line in the same message says "Session saved (with close-session)". A save alone, with no close, keeps the plain words, so the reader can tell at a glance whether `/close-session` still has to be run. A "STOPPED" line never means the close ran.

**Print the resume line itself, never only where it is.** When the save's next-session pin holds a line to paste into the fresh session (a `text` code block), copy THIS session's line into the final message, word for word, in its own `text` code block, under a short heading such as "Paste this into the new session". Read it from the pin as written on disk in this turn, never from memory. "Paste the pin's line from TODO.md" is not enough: the reader then has to open a hidden file to find it. When the pin holds lines from other sessions too, print only this session's and say in one line that the others belong to their own sessions. When the pin has no such line, say so in one line.


**Every close ends its final message with this bold line, on its own, even when the save ran earlier in the session and was not repeated:**

```
## **Session saved (with close-session)**
```

It is the line the user looks for. A close whose message carries only the plain "also ran close-session" words at the bottom reads as a save alone, and the close gets run a second time.

Do NOT attempt to close the Terminal window or drop any flag file.

## Don't use this skill if
- You only want to save context without cleanup. Use `/save-context` instead.
- You're not actually at the end of the work. Closing mid-task loses context.
- A save step failed. Surface the error and stop; fix it before wrapping up.
