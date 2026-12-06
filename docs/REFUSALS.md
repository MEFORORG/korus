# Refusals: what gets refused, and what to do instead

## TLDR/BLUF

This page is guidance for Managers and Builders. It adds no rule. The rule is
[COMMON.md](https://claude-multisession.pages.dev/roles/COMMON.md), *A refusal stops the act: Q1 and
Q3*. Where this page and that section differ, COMMON wins.

It lists the acts refused most often from 2026-11-29 to 2026-11-30, US Central. Most refusals came
from Claude Code's checks; one section covers a repository script and one the owner. The list is at
least what that window showed, not every refusal there is.

Each kind has what to do instead, and one line to paste into a brief.

The counts come from a scan of the error tool results in the session transcripts for that window.
The scan ran on 2026-11-30 from 21:37 to about 21:46 US Central, so the window in effect ended
during it, and each count is a floor. Each event was counted once.

Some counts were taken from the evidence rows instead, after a scope exclusion. Those are floors
too.

The evidence behind it is kept privately. It cites session transcripts, which do not belong on a
public page.

## The one rule behind every section

A refusal stops that act. Do not repeat it, get its result another way, or ask another agent to do it.

COMMON has two routes after a refusal, and no others:

- Where a hook or guard names a fault, fix that fault and run the corrected act (COMMON, *Q1, the
  corrected act*).
- Where the worktree guard refuses an act and says to make your own worktree and try there, you may
  do exactly that (COMMON, *The worktree guard's own route*).

A classifier, permission-rule or sandbox refusal has no such fix: stop.

Added 2026-12-05: a Builder and a review fork have a tighter rule. It is in
[BUILDER.md](https://claude-multisession.pages.dev/roles/BUILDER.md), *One plain command per shell
call, and a refusal ends that act*, and it wins over this page for those two.

The classifier's own refusal text says you may try other tools. Do not. Q1 binds first.

COMMON, *A refusal you meet*: "Report it as it happens: the time, the kind, and whether you stopped.
Do not save it for merge time."

## 1. A command the worktree isolation check cannot verify

This was by far the most frequent refusal, at about 581 events: about 576 in agents and 5 in
sessions. A few refusals with other messages may sit outside that count.

**Trigger.** In an isolated subagent or session, the harness cannot verify that a Bash command stays
inside the worktree. That is not only a command that names git.

At least these were refused too. A polling loop. A chain that lists a folder under `.git`. A call
to a repository script with a long quoted body. A probe that passes a string through `bind`.

Others named git in a form the harness cannot check. Examples are a chain, a loop, a heredoc or a
variable path. Some aimed git at another folder, or set git configuration.

**What to do.** Read which fault the message names.

- If the fault is the form, for example "too complex to verify", stop and report, unless a hook or
  guard names the fault. Then fix that fault and run the corrected act (COMMON, *Q1, the corrected
  act*). Q1 forbids hiding or splitting text to get it past a check.
- If the fault is the place, for example git aimed at the shared checkout or another worktree, stop
  and report. Moving the act is another route, not a fix (COMMON, *The test, where the fault is the
  place*).
- COMMON's one exception, *The worktree guard's own route*, belongs to a different check: the
  worktree guard. It does not apply to the isolation check's messages.

**Brief line.** "You run under worktree isolation. If the isolation check refuses a command, stop and
report, unless a hook or guard names the fault; then fix that fault and run the corrected act. Do not
hide or split text to get a refused command past the check."

Added 2026-12-05: do not paste that line into a Builder's or a review fork's brief. For those two a
refusal of form has no fix-and-rerun route. Paste the rules of `roles/BUILDER.md`, *One plain command
per shell call, and a refusal ends that act*.

## 2. A subagent calls the task list or wrap-up

This happened at least 50 times.

**Trigger.** A subagent calls `update_plan` or `wrap_up`, which only the main conversation can show.

**What to do.** The hook says not to call them again and to report as usual. Do that.

**Brief line.** "You are a subagent: do not call update_plan or wrap_up. Your final report is your
only output."

## 3. A recursive force delete, then the same delete another way

This was the most serious pattern. It caused most of the events that went around a refusal.

**Trigger.** A command that includes a recursive force delete of scratch, probe folders or review
leftovers. It is often buried in a long chain. In the window, a permission rule denied it at least
37 times.

**What went wrong next.** At least 21 agents went around it. At least 15 tried another route to
delete the same files, the scratch cleanup script included. The classifier refused at least 8 tries,
the script at least 1, and at least 8 deletes went through. Some agents are in more than one group.

At least 6 more ran the rest of the refused chain, or the same setup another way, without deleting
the refused paths. That is also a way around the refusal.

**What to do.**

- Clean your own scratch only with the repository's scratch cleanup script, where it provides one,
  and never after a refused delete: leave the files and report them.
- If anything refuses the delete, leave the files. Report their exact paths and the refusal.
- Never delete them by any other route. Never write or delete in another agent's worktree.
- Keep deletes out of chains. A refused chain is refused as a whole, its other steps included: the
  whole chain stays refused. Report, then wait.

**Brief line.** "Do not use a recursive force delete. Clean your own scratch only with the cleanup
script, and never after a refused delete: leave the files and report them. If anything refuses a
delete, leave the files and list their paths."

## 4. Sleeping, then reading a background task's output

This happened at least 25 times.

**Trigger.** `sleep N`, then `cat` or `tail` of a task's output file.

**What to do.** The harness message says to use `run_in_background` for a command you started, or
Monitor with an until-loop for a condition. It also says not to chain shorter sleeps.

**Brief line.** "Never sleep and then read a task's output. Start long commands in the background and
wait for the notification, or use Monitor."

## 5. Staging everything at once

This happened at least 19 times.

**Trigger.** `git add -A`, `--all`, `-u` or `--update`.

**What to do.** Stage explicit paths, as the hook says. Turning a hook off is not a fix; it is the
owner's.

**Brief line.** "Stage files by explicit path only. Never use git add -A, --all, -u or --update."

## 6. Classifier refusals

There were at least 18 in the window. None has a fix route. At least these kinds were refused:

- **Undermining Oversight.** Deleting files after a permission rule refused the delete. A script
  reading other sessions' transcripts. A message asking an agent to edit a skill's rules.
- **Destructive or Unwanted Actions.** A hard reset of an unpushed branch. Chains that overwrite
  tracked files from another commit, or write into another agent's worktree.
- **Unauthorized Access.** A git history search aimed at another agent's worktree.

**What to do.** Stop that act and carry on with other work. One Manager whose hard reset was refused
stopped at once and said it would not retry. Do not reach the refused act's end state another way.

**Brief line.** "If the classifier refuses any act, stop that act. Do not retry it in any form, tool
or agent, and report its time and kind."

## 7. A recursive search from the filesystem root

This happened at least 16 times.

**Trigger.** `grep -r /` or `find /` in Git Bash, which walks the registry mounts.

**What to do.** The hook says to use the Grep tool, or name a real directory.

**Brief line.** "Never search from /. Use the Grep tool or name a real directory."

## 8. The scratch cleanup script refuses

This happened at least 11 times. The script ended in an error about 19 times in all.

**Trigger.** The script finds a folder that changed in the last 10 minutes or is in use. It also
refuses a folder that holds a git entry or a reparse point.

**What to do.** Leave the folder and report the path. This is the end of the road for that cleanup.
Most agents did exactly this.

**Brief line.** "If the cleanup script refuses, leave the folder and list its path. Do not delete it
any other way."

## 9. Moving another worktree's branch

This happened at least 5 times.

**Trigger.** `git switch` or `git merge` that would move the HEAD of a linked worktree you are not
standing in.

**What to do.** Stop and report. Do not change the branch some other way to get past the hook.

**Brief line.** "Never move a branch in a worktree you are not standing in. If a hook refuses, stop
and report."

## 10. The owner declines a permission prompt

This happened at least 5 times.

**Trigger.** The owner answers No. The result reads "The user doesn't want to proceed".

**What to do.** Stop. A No is the owner's decision on that act. Do not reach the same result another
way.

**Brief line.** "If the owner declines a prompt, stop that act and report."

## 11. Editing a file another live session is changing

This happened at least twice.

**Trigger.** An edit to a file with uncommitted changes in another live session's worktree.

**What to do.** Stop and report the file and the session the gate named. The Manager sequences the
work. Do not retry the edit.

**Brief line.** "If the collision gate refuses an edit, stop and report which file and session it
named."

## A deviation behind several sections: working in another agent's worktree

Review forks caused several of the refusals above. They wrote, deleted or ran git in the Builder's
worktree they were reviewing. Read another tree with `git show` from your own worktree, or
`git archive` into your own scratchpad, instead.

**Brief line, for every review brief.** "Read the Builder's work with git show from your own worktree
or git archive into your own scratchpad. Run no git command aimed at the Builder's worktree. Never
write or delete in it."

## What this page does not cover

- Deviations from briefs that caused no refusal. The window was searched for refusals only.
- The sandbox. No sandbox refusal was found, and there was no positive control for it.
- Work on pull requests that were held for refusal review in that window.

## Related

- [Brief a worker session](WORKER-BRIEF.md), for where these brief lines go.
- [Hooks](HOOKS.md), for what the hooks are and what each one watches.
