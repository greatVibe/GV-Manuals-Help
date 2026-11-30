# Plan work with org tasks, to-dos and schedules

Your organisation has one shared task list that people and agents on any of
your nodes can see and act on. Use it for work that outlives a single turn:
follow-ups, checks someone must do, and recurring jobs.

- **Task:** a piece of work for a person, an agent or both.
- **To-do:** a private task only you can see.
- **Schedule:** a rule that creates a task on a repeating date, such as
  "every weekday at 09:30".

You can manage all three by asking your agent, and see them in the
[Agenda](use-the-agenda.md).

Current task state, latest run state and a saved result are separate facts.
A run can finish while the task waits for a person's approval. Ask the brain
to check current task and run evidence; missing evidence does not prove no
work happened. Continuing existing work keeps the original task. Do not
create a duplicate to get around an active run, a review hold or missing
permissions.

## Where a task lives

| Scope | Who can see it | Good for |
| --- | --- | --- |
| Organisation | Everyone in the organisation | Company-wide work |
| Mesh | People with a role on that mesh | A team's work |
| Node | People with a role on that node's mesh | Work tied to one machine |
| Private | Only you, and an assignee you name | Your own reminders |

A task's scope cannot change after it is created.

## Who does the work

| Performer | Meaning |
| --- | --- |
| Human | A person does it. |
| AI | An agent does it and attaches its result card. |
| AI then human | An agent prepares the work; a person reviews and approves it. |
| Script | A registered script on one node would do it, without an AI turn. |

People change who does a task, and who owns it, with **Change assignment**
in the [Agenda](use-the-agenda.md). The performer cannot change while an
AI-prepared draft waits for approval or an AI run is active.

**A due time alone does not authorise an AI run.** Choose **Run now with AI**
to start permitted work now. **Run at due** explicitly prepares and confirms
a one-off future run where available. Accepted AI schedules can create and
run occurrences through the enabled run service, subject to their confirmed
authority and current permissions. Read the run receipt and task status;
a saved task is not proof that a worker started.

Brain Talk can propose work or run a cited existing task. A current owner or
admin org policy can allow covered work without another confirmation. Requests
outside that policy still need review. Script tasks are recorded, but do not
assume automatic script execution is available.

## A task's life

| Status | How it gets there |
| --- | --- |
| Open | Created, or reopened with a reason |
| In progress | Someone started or claimed it |
| Blocked | Stopped, with a reason; unblock to continue |
| Draft ready | AI-prepared work submitted for review |
| Done | Submitted, or a draft approved |
| Skipped | A scheduled occurrence passed over, with a reason |
| Cancelled | No longer needed |

Rules worth knowing:

- **Evidence first.** A checklist item marked "evidence required" must be
  ticked with a link or reference before the task can be submitted. AI and
  script work needs its result card attached.
- **People approve.** Only a signed-in person can approve AI-prepared work.
  An agent can submit a draft but cannot approve it.
- **Proposals.** A task created as a proposal is visible only to the people
  who can accept it. They accept it or turn it down.
- **Private to-dos** can be marked done in one step.
- **Some steps need a reason:** blocking, skipping a scheduled occurrence and
  reopening a finished task.

## Finishing a task: the completion record

Every finished task keeps a short record of what was done, who finished it
and when, with its evidence. The Agenda shows it as **Outcome** on the task
and in **Done today**.

| Task | What finishing needs |
| --- | --- |
| Human task | Nothing extra; a short summary is welcome |
| Human task in a sprint | A summary of what was done (up to 500 characters) |
| AI or script task | Its result card as evidence. A person may instead finish it with a summary |
| AI then human | The agent submits its card; a person approves with a summary |

Select **Complete** in the Agenda and fill in **What was done**. It says
"required" when the task needs it. Reopening or rejecting a task clears its
record.

## Due times, reminders and snoozing

Give a task a due time and time zone. When it falls due, a reminder reaches
the assignee (or the queue, or the creator when nobody is assigned). A
schedule can add an earlier reminder and an overdue alert for each task it
creates: ask your agent, for example "remind me two hours before and tell
me if it is still open a day later". The Agenda cannot set these yet, and
reminders show in an open dashboard; they are not sent to phones yet.

Snooze a task to hide it from reminders for a while (up to 90 days). It stays
on the list and shows as snoozed.

## Who can do what

| Action | Organisation task | Mesh task | Private |
| --- | --- | --- | --- |
| See it | Every member | Mesh members | Creator and assignee |
| Work on it (start, tick, comment, submit) | Admins, or the member it is assigned to | Mesh admins, or the assigned mesh member | Creator and assignee |
| Create, assign, edit, cancel, approve | Organisation owners and admins | Organisation or mesh owners and admins | Creator |

Node tasks follow the mesh column, and a node's owners and admins can also
manage them. Where your organisation allows it, mesh members can create mesh
tasks too. Anyone can create private to-dos.

An unassigned open task can be claimed by any member who could work on it.
Elevated greatVibe support staff can read organisation, mesh and node tasks,
never private ones, and cannot change them.

## Schedules

A schedule creates one task per occurrence. Set:

- **Repeat:** daily, weekly on chosen days, or monthly on chosen dates, with
  an optional interval such as "every 2 weeks".
- **Time and time zone:** for example 09:30 in your city. Daylight-saving
  changes are handled.
- **Start date** and an optional **end date**.
- **Lead time:** how early the task appears before it is due (15 minutes to
  7 days; 12 hours by default).
- **Due after:** an optional gap between the scheduled time and the due time.
- **Missed occurrences:** after an outage, create only the latest one (the
  default), all of them (up to 7), or none.

Each occurrence is created once, even if something retries. You can pause,
resume or delete a schedule; the Agenda shows its next runs.

You can schedule work for people, for scripts and for AI. An AI schedule
says what kind of work it is (research, review or build) and what the AI
should do. Future execution requires accepted run authority and an enabled
run service. A task occurrence or due reminder alone does not grant it.
A sprint's ceremonies are AI schedules too (see
[Run sprints and projects](run-sprints-and-projects.md)). A node
that has not updated yet cannot create AI schedules or reminder settings;
update it from its System card.

## Short conversational checks

For a one-off read-only follow-up such as "Check this review again in three
minutes" or "Check the review in 3mins from now and report back to me", use
[Brain Talk](talk-to-your-org-brain.md#short-delayed-checks). Name one check
and one delay. It can save a lightweight delayed check separately from this
task list, without a repeating schedule.

Look for the saved receipt and due time. A promised answer is not a saved
check, and a saved check is not proof that its result was delivered. This
path grants no permission to edit files, start jobs or deploy anything.

## Try these prompts

- "Create an org task for Sam to renew the example.com certificate, due
  Friday 17:00, high priority, with a checklist."
- "Add a private to-do: call the accountant tomorrow at 10:00."
- "Every weekday at 09:30, create a task to check the overnight build."
- "List my open tasks that are overdue."
- "Propose a task for the team admins: tidy the old staging buckets."
- "Snooze task <id> until Monday 9:00." (in the Agenda)
- "Find duplicate or stale tasks we could merge."
- "Write a report of what the team finished this week for the leads."

## For agents

| Tool | Use |
| --- | --- |
| `org_task_create` / `org_task_update` | Create; edit fields or move status with `op` (start, submit, approve, reject, block, unblock, skip, cancel, reopen, accept) |
| `org_task_list` / `org_task_get` | Filter by mine, status, scope, label, sprint, project or due date |
| `org_task_claim`, `org_task_tick`, `org_task_comment`, `org_task_report` | Claim, tick a checklist item with evidence, comment, attach a result card or link |
| `org_task_suggestions` / `org_report_create` | Stale or duplicate pairs to merge / a read-only written report |
| `org_todo_add` / `org_todo_list` / `org_todo_done` | Private to-dos |
| `org_schedule_create` / `_list` / `_pause` / `_delete` | Schedules (`pause` with `resume: true` resumes) |

Writes need the task's current version. Check the list before creating, so
you update or comment instead of duplicating. Never put secrets, tokens or
personal data in task text. Every input, the status table, the completion
record rules and the errors you may see are in
[Org work tools for agents](../reference/org-work-tools.md).

## Related

- [Use the Agenda](use-the-agenda.md)
- [Run sprints and projects](run-sprints-and-projects.md)
- [What is the org brain?](../concepts/what-is-the-org-brain.md)
- [Org work tools for agents](../reference/org-work-tools.md)
