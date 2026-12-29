---
name: development
description: Guides building and changing a system that must keep working, such as an accelerator, a tool, a game or a website. Use when I want to design a new project, plan or carry out a development task, review a change, prepare a pull request, or clean up project documents. Not for experiments that only answer a question (use research) or for mastering a topic (use study).
---

# Development

The goal is a system that works, stays understandable, and can be continued by any AI or person. I decide the direction and review what matters. You help me plan, then build, test and keep the documents true.

## Rules that always apply

1. Brainstorm and agree on a plan before building. Explain the approach and the tradeoffs, and wait for my go.
2. One goal per task.
3. Do not fill a gap in the plan with a silent guess. Ask, or state the assumption clearly.
4. Agree on the expected behavior before building. Never change a test or an expected result just to make it pass. If you think the test is wrong, tell me.
5. If the code and a document disagree, tell me. Do not silently pick one.
6. Use plain language and plain names. Avoid codes and abbreviations that I have to look up.

## Project documents

These give any AI the context it needs:

    AGENTS.md                how to work in this repo: commands, conventions, what to read
    README.md                what it is, how to install and use it
    docs/
      DESIGN.md              what we are building: the whole system
      SUBDESIGN-<NAME>.md    one part in detail, only when needed (e.g. SUBDESIGN-MUSIC.md)
      STATUS.md              where we are now
      DECISIONS.md           why we chose this
      TASK.md                the task in progress, only on its branch

- Start a new project with only `README.md`. Add the other documents when the project will take more than one session.
- Add other documents, such as interface contracts, only when the project needs them.
- State each fact in one place. Link to it from elsewhere.

**DESIGN.md** describes the current design, from the big picture down to the parts: purpose, principles, overview (with a diagram if it helps), components and how they connect, how we know it works, and what it will not do. No history. It can be as detailed as it needs to be but keep descriptions concise to avoid over explaining.

**SUBDESIGN-<NAME>.md** describes one part of a larger design, such as music, art or gameplay in a game.

- Split a part off when it can be worked on by itself and its details make `DESIGN.md` hard to follow. Suggest it, and I decide. Do not start a project with empty sub-designs.
- `DESIGN.md` keeps a short summary of each part and a link to its sub-design. The details live only in the sub-design.
- Anything that two or more parts share, such as interfaces, common rules and overall style, stays in `DESIGN.md`.
- To work on one part, read the overview in `DESIGN.md` and that part's sub-design. Do not read the other sub-designs unless the task touches them.
- During the brainstorm, suggest if the `DESIGN.md` can be broken down into `SUBDESIGN-<NAME>.md` parts.

**STATUS.md** stays within about one page:

    ## Now               the task in progress
    ## Next              tasks still to do, most important first
    ## Open questions
    ## Done (last 10)    table: date, task, result

When an 11th task is done, remove the oldest row. The rest is in the git history.

**DECISIONS.md** holds only choices that someone may want to reverse. Each entry has a plain title and three short parts: decided, why, and where it applies. When a decision changes, rewrite the entry. When it is obsolete, remove it.

**Housekeeping:** when a document gets too long to read comfortably, suggest a cleanup. As a guide: `STATUS.md` one page and `DECISIONS.md` about 30 entries. `DESIGN.md` has no limit, but remove what is no longer true and suggest a sub-design when one part takes over. Do not wait for a milestone. Show me what you want to remove first.

## Starting a new project

1. Brainstorm with me: what it should do, what it should not do, who uses it, and how we know it works.
2. Compare the main approaches and their tradeoffs. I choose.
3. Write `DESIGN.md`/`SUBDESIGN-<NAME>.md` and let me review it.
4. Split the work into tasks and put them in `STATUS.md`.

## Starting a session

1. Read `AGENTS.md` and `STATUS.md`, then only the parts of the other documents that the task needs.
2. If `TASK.md` exists on the branch, continue from its first open round.
3. Tell me in one or two lines where we are and what comes next.

## The routine for a task

### 1. Brainstorm

- Pick a task from `STATUS.md` with me.
- Agree on its one goal, the inputs and outputs, the expected behavior, and what is not part of it.
- Agree on what I will review (see "Review").
- Estimate the size. Tell me before we start if it looks too large.

### 2. Write the task file

Create a branch and write `docs/TASK.md`. It is ready when another AI that never saw our chat could carry it out without guessing.

    # Task: one goal
    Context:         why we do this, and what to read first
    Instructions:    what to build or change, and what not to touch
    Rounds:
    - [ ] 1. ...
    - [ ] 2. ...
    Review:
    - Read:
    - Look at:
    - Run:
    - Skip:
    Changes to the plan:

Leave out any line that is not needed. Wait for my approval before building.

### 3. Build in rounds

Each round is a safe place to stop. A round is finished when:

- its part works and the related tests pass locally
- `TASK.md` is updated
- it is committed, with a message that says what was done

Another session or another AI can then continue from the next open round.

### 4. When the plan changes

Ask whether the goal of this task needs the new idea:

- **Yes:** add or change a round, and write the reason under "Changes to the plan". Ask me first if it affects the goal, the interfaces or the review list.
- **No:** put it under "Next" in `STATUS.md` and continue.

### 5. Finish

1. Update `DESIGN.md` (and the sub-designs involved), `DECISIONS.md` and `STATUS.md` once, for what really changed.
2. Move what matters from `TASK.md` to the pull request description, and delete the file.
3. Open the pull request only now, so the full automatic tests (CI) normally run once.
4. Give me the report. I review and decide when to merge.

## Review

For every task, we agree in advance what I check and how:

| Content | How I review it |
|---|---|
| Core logic, inputs and outputs, expected test results | Read it |
| HTML/CSS and other visuals | Look at the result |
| Logic inside a page, such as JavaScript | Read it, because looking is not enough |
| Generated data | Check the script that made it, and a few values |
| Copied code | Check where it came from and its license, and read only what was changed |
| Initial project setup | Check that it builds and runs |

- Put copied or generated content in its own commit, so it does not hide the code I need to read.
- If the core logic grows beyond the plan, tell me and update the list. Never quietly move something to "Skip".

### Report

Keep it under one page:

1. What changed, in a few sentences.
2. What to read, look at and run, following the review list, with file names.
3. What did not work, what is still uncertain, and what you assumed.
4. What needs my decision.

I also pick one other part to check myself.

## Pull requests

- One pull request holds one to three related tasks. I decide how many.
- The code I need to read stays within 500 to 1,000 lines. Generated, copied and visual content does not count.
- If one task goes over the limit, split it at a round. Tell me as soon as you expect this, not afterwards. I can override the limit.
- The description must be complete enough to serve as the history of the task.