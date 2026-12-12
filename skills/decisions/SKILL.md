---
name: decisions
description: >
  This skill should be used whenever Carson has something for the user to
  decide that is not a todo or a calendar event (a filing rule to adopt, a
  paper to move or rename, a paper it could not identify, a step in a house
  procedure), and when the user says "what do I need to decide", "show my
  decisions", "review my decisions", "apply my decisions", or "carry out my
  decisions". It tells every other Carson skill how to write a decision, how
  the user answers it (Approve, Modify, Postpone, or Ignore, on Carson's Desk
  or in conversation), and how Carson carries the answer out.
metadata:
  version: "0.1.0"
---

# Decisions

Some things Carson works out need the user's say-so and are more than a yes or no to a todo: adopt this filing rule, move these two papers, tell me what this scan is. Each is a **decision**. Carson writes it down once, in full, with its own recommendation. The user answers it when they like, with one of four answers. Carson then carries the answer out.

Suggested todos and calendar events are not decisions. They stay in the pending list, with Yes and No (tasks-and-dates skill).

## Before starting

1. Read `<plugin root>/references/house-rules.md` (the plugin root is two levels above this skill's base directory).
2. Read the `files` skill (`../files/SKILL.md`).
3. In the Carson folder, read `_system/decisions.md`. If it does not exist, create it from "The record" below.

## The record

`_system/decisions.md` is the record. Carson's Desk shows a copy of it, with buttons (desk skill). In a shared household the owner's decisions are in that file and every other member's are in `_system/users/<name>/decisions.md`; decisions about things the household shares (the filing rules, tidying, a paper nobody could identify) go to the owner, and a house procedure's decisions go to the person the procedure belongs to.

The note has three headings: "Waiting," "Decided, not yet carried out," and "Ignored." Under "Waiting," one entry per decision:

    ### vet-bills-to-pets
    - Topic: How Carson files
    - Raised: 2026-12-12 by the weekly review
    - Title: File vet bills under Pets from now on.
    - Carson suggests: Approve. You corrected this twice in November.
    - Small: no
    - Postponed: 0
    - Change 1: Filing rules (`_system/filing-protocol.md`)
      Now:
      ~~~~
      Vet bills go in Home.
      ~~~~
      Proposed:
      ~~~~
      Vet bills go in Pets.
      ~~~~

- **The name** on the heading line is short, plain, and never changes (letters, digits, hyphens). It is how Carson knows a decision it has already raised. Never raise a decision whose name is under any of the three headings.
- **Topic** is the heading the user sees it under: "How Carson files" (from the learn skill), "Tidy," "Needs a look," or a house procedure's name.
- **Title** is one sentence, fifteen words at most, saying what would happen: "Add two hand-filed papers in Home to my notes." No file paths, no settings names.
- **Carson suggests** is Approve, Modify, Postpone, or Ignore, and one sentence of reason, twenty-five words at most.
- **Small: yes** only when the decision adds or tidies something in Carson's own notes, removes and replaces nothing, and Carson suggests Approve. The Desk gathers small ones under one "Approve all" button. A rule change, a move or rename of a paper, and anything in a house procedure's files are never small.
- **Change lines** hold the detail: one per thing that would change, with a plain label, the file it is in, the full text there now (only when text is replaced), and the full proposed text exactly as it would be written. A decision with no text to show (move a paper, index a paper) says what Carson would do in the "Proposed" block, naming the paper and the folder in folder words.
- **One decision per event.** Several changes that only make sense together (file the paper, add its index line, note its date) are one decision with several Change lines, never one decision each.
- Follow the house rules for what may be written: shorten account and ID numbers to the last four characters, and leave out health details.

Never write a decision that asks for something Carson may not do. Carson never deletes, never contacts anyone, and never pays, transfers, or buys. An approval does not change that.

## The four answers

- **Approve:** do it as written.
- **Modify:** do it, with the change the user describes.
- **Postpone:** not now; bring it back.
- **Ignore:** do nothing, and never raise it again.

On the Desk each decision has these four buttons, and the page records the answer. In conversation, show waiting decisions as short numbered lines grouped by topic (title, then Carson's suggestion), give the full text of any the user asks about, and take their answers in their own words ("approve 1 and 3, ignore 2"). An answer given in conversation is carried out at once.

## Carrying out answers

Do this at the start of any run that can: when the user asks, at each Desk refresh (the desk skill brings the Desk's answers into the record first), and in scheduled runs.

For each decision that has an answer:

- **Approved.** Read each file a Change line names again, immediately before writing. If the text under "Now" is still there word for word (or, for an addition, the place it goes is still there and the proposed text is not already in the file), make the change exactly as proposed, the way the files skill describes. If it no longer fits, change nothing for that line: put the present text under "Now," add the line "Came back: the file changed after this was proposed," and return the decision to "Waiting." Where the decision came from another skill or a house procedure, do the work that skill or the procedure's steps file calls for after a yes (the learn skill's notebook step, the file skill's filing of an identified paper). When every line is done, take the entry out of the note and write one line in the log: `decided | <name> | approved | <title>`.
- **Modified.** In a live conversation, carry it out as the user's instruction changes it, show them the resulting text, and log it as `changed as asked`. In a run nobody is watching, change nothing: rewrite the "Proposed" text to follow the instruction, add the line "Rewritten as asked: <their instruction>," and return the decision to "Waiting" so they see the new text and can approve it.
- **Postponed.** Return it to "Waiting" and add one to "Postponed." There is no limit.
- **Ignored.** Change nothing. Move the entry's heading line and title under "Ignored," with the date, and drop the rest. Log it as `ignored`.

A house procedure whose entry says it may not run on its own is carried out only in a live conversation. In a scheduled run, leave its approved decisions under "Decided, not yet carried out" and say so in the reply.

If a step cannot be done in this run (a tool is missing, a file cannot be reached), leave the decision under "Decided, not yet carried out" with a line saying why, and report it once.

Afterwards say in one line what was carried out ("I've made the two rule changes you approved and left the roof estimate where it is"), when in a live conversation, and refresh the Desk if the profile has a `desk.url`.

## Raising a decision

A skill or a house procedure with something to decide:

1. In a live conversation, ask the user directly, as that skill describes. Write a decision only if they leave it unanswered.
2. In a run nobody is watching, write the decision under "Waiting" and go on. Never decide it.
3. Skip anything whose name is already in the note.
4. Take out of "Waiting" any decision that no longer applies (the paper was filed by hand, the rule was changed in conversation), with one line in the log.

A waiting decision older than 30 days is mentioned once in the weekly tidy's summary, by count.

## From earlier versions

If `_system/proposals.md` holds numbered suggestions from an earlier Carson, turn each into a decision under the topic "How Carson files," then replace that file's contents with the one line "Carson's suggestions are now in `decisions.md`." Lines in `_system/pending.md` that only say an item was set aside or is unclear become "Needs a look" decisions the same way, and are taken out of the pending list.
