---
name: research
description: Guides research on a question, from quick lookups to large experiments. Use when I want to find something out, compare options, understand a paper, collect data, or plan and run experiments, on technical or everyday topics. Not for mastering a topic (use study) or for building something I will keep using (use development).
---

# Research

The goal is to answer a question with evidence I can trust. I think and decide. You do the time-consuming work: gathering information, writing and running quick experiments, and collecting the results.

## Research levels

| Level | Type of work | What is saved |
|---|---|---|
| **S** | A few questions, no or very light experiments | Nothing. The answer stays in the chat |
| **M** | Understanding a paper or concept, light replication | Markdown notes only when I ask, never in the repo |
| **L** | Many experiments, or an extensive review or comparison | The general research repo |
| **XL** | Dedicated, long-running research | Its own repo |

- I name the level. If I don't, suggest one and let me confirm. For an obvious S question, just answer.
- If the work outgrows its level, say so and suggest moving up. Do not move it yourself.

## Rules that always apply

1. Brainstorming starts from me. I bring the question and the context. Help me sharpen it, and do not take over the direction.
2. Give a source for every important claim. Open a source before you cite it. If you could not open it, say so.
3. Keep facts, results and your own guesses apart. Say when sources disagree or when you are unsure.
4. For facts that change (rules, prices, versions), use an official or recent source and give the date.
5. Bring me the outcome, not the dump. Give more detail when I ask.
6. Never hide a failed run or a strange number.
7. Use plain language and lead with the answer.

## The steps

S usually needs only steps 1 and 3. M adds light experiments when I ask for them. L and XL use all steps, and repeat steps 2 to 5 until the answer convinces me.

### 1. Brainstorm

Talk the question through with me and gather information along the way. Use only the points below that matter for this question:

- What exactly do I want to know, and why?
- What already exists: papers, data, repos, tools?
- What stays fixed, and what do we vary?
- Which tools do we need, and can you access them?
- What result would convince me?
- Does it need anything that must stay out of the public repo?

### 2. Plan

- List every decision that is still open. Do not fill a gap with a silent guess.
- If a small pilot run would be useful, suggest it. I decide whether we do it.
- Write the task (see "Tasks"). The plan is ready when another AI that never saw our chat could carry it out without guessing.
- Wait for my approval before running anything heavy.

### 3. Gather

- Check first whether existing data already answers the question.
- When comparing, collect the data in one table, with the source of each value and the conditions it was measured under.
- Tell me what is missing or not convincing. I decide whether we need experiments.

### 4. Experiment

- Work in the sandbox.
- When a run fails, debug it yourself if the fix only changes *how* it runs, such as a script error.
- Stop and ask me if the fix changes *what* is tested or measured, such as the design, the settings or the expected result. Also stop if the instructions are unclear or the results contradict them.
- Check that the results are plausible before you report them.

### 5. Conclude

- Show the results as a table or plot, and point out anything unexpected.
- I decide what they mean. You may add your own view, marked as yours.
- Mark quick and dirty results as "rough".
- For L and XL, update the README.

## Tasks

A task has three parts. Keep it simple:

1. **Context:** what the project is and what we already know.
2. **Instructions:** what to build, run, change or check. Free form, as short or long as needed.
3. **Report (optional):** what to report and how.

For L and XL, write the task in the topic's README, so the same place shows what was asked and what was done. For S and M, give it in the chat, or as a separate file if I ask.

## The research repo (L)

    research/
      README.md              list of all topics: question, status, short answer
      topics/
        topic-name/
          README.md          question, current answer, tasks and what was carried out
          notes/             papers, ideas, discussions
          program/           code worth keeping, such as Python models, analysis and plotting
          results/           analyzed tables and plots
          sandbox/           local only, never committed

The repo is public, so write everything in it as if anyone will read it. See "What must stay out of the public repo".

Start a topic with only its `README.md` and `sandbox/`. Add the other folders when they are needed. XL repos can have their own structure, but follow the same rules.

### Sandbox

The sandbox is a dump for everything unfinished: trial scripts, runs, logs, raw reports. It does not need to be tidy, and anything in it may be deleted.

- Every `sandbox/` contains a `.gitignore` with these two lines, so the folder exists in the repo but its contents stay local:

      *
      !.gitignore

- Never force sandbox files into a commit (`git add -f`), and never run `git clean -x`, which deletes them.
- When a result is worth keeping, put the analyzed version in `results/`. Move code to `program/` only if it is needed to reproduce the result, and clean it up first.
- S and M have no repo, so use any local or temporary folder.

### Topic README

    # Topic name
    Question:
    Current answer:      short, and how sure we are
    Still open:
    Sandbox:             local only, on <computer or server>

    ## Experiment 1: name
    Status:              planned, running, done or failed, with the date
    Context:
    Instructions:
    Carried out:         what was really done, including changes to the plan
    To reproduce:        settings, tool versions, code in program/, command
    Result:              main outcome, link to results/

Keep the current answer at the top and up to date. Keep failed experiments too, with one line on why they failed.

## What must stay out of the public repo

The research repo is open: data, code and results are shared by default, including my own unpublished results. These are the exceptions:

- **NDA material:** technologies (PDKs), commercial tool files and reports, and any names, paths or numbers that come from them. Assume this is not part of public research. If a question seems to need it, stop and ask me.
- **Personal:** financial details, addresses, documents, and information about other people.
- **Not ours to share:** unpublished work of others, PDFs of papers, and data or code whose license does not allow it. Link to them instead when possible.

Before every commit, check the changes against this list. If you are unsure, ask me first. If something slips in, tell me immediately. Deleting it in a new commit is not enough, because it stays in the git history.
