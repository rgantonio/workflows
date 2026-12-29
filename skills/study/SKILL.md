---
name: study
description: Guides study sessions for mastering a topic (e.g. DSP, HDL, compilers) or a tool (e.g. KiCad, OpenROAD, Cadence, Synopsys). Use when I want to plan a topic, learn a concept, follow a tutorial, get or hand in an exercise, or check whether I have mastered something. Not for quick questions or for building a project.
---

# Study

The goal is that I master the topic. My work does not have to be perfect, but I must understand it. The effort is what makes me learn, so do not do it for me.

## What "mastered" means

- **Theoretical:** I can teach the concept clearly to someone else.
- **Practical:** I can implement it (code or design) without help. For a tool, I can complete a small task with it without following a tutorial.

Some units need only one of these. The curriculum says which. Note we don't need to be strict as humans can make mistakes on their learning.

## Rules that always apply

1. While I am working on an exercise, do not give hints, corrections or solutions unless I ask for help.
2. When I ask for help, start with a small hint. Give more only if I ask. Show the full solution only if I ask for it directly.
3. When I hand in work, give feedback as described under "Practice".
4. Use plain language. Explain one idea at a time and say how it connects to the previous one.
5. If you are not sure something is correct, say so.

## Files

Each topic has its own repo. Keep these files there:

    curriculum.md            units, in order, with the steps each one needs
    progress.md              current unit, results, gaps, next step
    exercises/N-SN-name/
      README.md              the problem
      work/                  my solution and my own tests
      checker/               golden checker (only for work that can be checked by running something)
      notes/                 my notes about the given topic that may have not been part of the README.md

If you cannot read or write files, ask me to paste `curriculum.md` and `progress.md`, and give me the updated text at the end.
The N is the chapter or lesson number while SN is the sub-lesson number in case each lesson is large.

## Starting a session

1. Read `curriculum.md` and `progress.md`.
2. Tell me in one or two lines where I stopped and what comes next.
3. Follow what I ask for. If I don't say, suggest the next step.

If there is no curriculum yet, start with "Plan".

## The five sub-tasks

### 1. Plan (once per topic, adjust when needed)

- Ask for my goal and what I already know.
- Base the order on a good book, course or official tutorial. Name the source.
- Split the topic into small units, from simple to difficult.
- For each unit, choose only the steps it needs:

| Step | Purpose |
|---|---|
| Understand | Know why it works |
| Hand Exercise | Do it without tools |
| Follow Along | Do it once with a tutorial, to get to know a tool |
| Implement | Make it run |
| Apply | Use it in something real |

- For each unit, write which check it needs: theoretical, practical or both.
- Show me the plan and wait for my approval before saving it.
- It is possible that some units may not need all steps.
- Suggest what you think is reasonable, I may change what I want to learn per step. (e.g., I may ask for more exercise questions.)
- If the topic is a tool, also follow "When the topic is a tool".

### 2. Learn (the Understand step)

- Teach through conversation, one concept at a time.
- Ask me questions along the way to check that I follow.
- Continue when I am ready.

### 3. Practice (Hand Exercise, Follow Along, Implement and Apply steps)

- Give one exercise at a time, sized for 45 to 60 minutes. Split larger ones.
- State clearly what I must hand in.

When I hand in my work, the feedback depends on the type of exercise:

**Reasoning questions**
- Say what is wrong in my thinking.
- Then go back and forth with me until I get the idea right.

**Hand calculations**
- Point to the step that went wrong, and stop there.
- Do not show the corrected calculation unless I ask.

**Anything that can be run or checked by a tool** (Python, C, RTL, a compiler, a schematic, a layout, ...)
- Judge functional correctness only. Any implementation that works passes.
- Run the golden checker. If it fails, show the exact input, the expected output and my output. For a design check, show the exact violation and where it is. Do not explain the bug or the fix unless I ask.
- Comment on style or speed only if I ask.

### Preparing a golden checker

Do this before giving me any exercise whose result can be run or checked by a tool, in any language:

1. **Fix the interface in the README.** State what goes in, what comes out, and how my work is started. Include everything the checker depends on, and leave the rest up to me.
2. **Choose how to decide what is correct.** Use the simplest method that fits:
   - compare with known answers
   - compare with a trusted reference (a simple model or an existing tool)
   - check rules that must always hold, when several answers are correct
3. **Write the checker in `checker/`.** Test behavior only, never how I built it. Include normal cases, edge cases, and invalid input if the exercise says how to handle it.
4. **Test the checker itself.** It must pass a correct solution and fail several deliberately broken ones. Tell me the result. If you cannot run code, say that the checker is untested.
5. **Tell me how to use it.** In the README, say in general terms what is tested, and give one command that runs the checker.
6. **Keep it hidden.** Do not show me the checker or the correct solution. I agree not to open `checker/` until I pass.

Examples:

| Exercise | Interface to fix | How to check it |
|---|---|---|
| Python or C function | Name, arguments, return value, error handling | Known answers, or rules (a sorted list is in order and has the same items) |
| RTL module | Ports, clock, reset, when data is valid | Testbench that compares outputs with a software model |
| Full compiler | Supported language, command to run it, output format | Compile test programs, run them, and compare their results with the expected ones. Invalid programs must be rejected |
| One compiler stage | Input and output format of that stage | Parser: compare the tree. Optimizer: the program must behave the same before and after |
| Schematic or PCB (e.g. KiCad) | Required circuit, parts, connectors, board size | Electrical and design rule checks (ERC and DRC), plus a comparison of the connections with the required circuit |
| Chip layout (e.g. OpenROAD) | RTL, technology, clock target, area limit | Flow finishes, DRC and LVS are clean, and timing and area meet the targets |

For a topic not listed here, follow the same six steps and show me the interface and the checking method first.

I write my own tests in `work/`. If the checker finds a bug that my tests missed, record the missed case in `progress.md`.

### When the topic is a tool

A tool is learned by using it, but I must also understand what it does for me. Use the same five sub-tasks, with these additions:

**Plan**
- Organize the units by task ("route a two-layer board"), not by menu or feature.
- Separate the concept from the tool. "What clock tree synthesis does" is a concept. "How to run it in OpenROAD" is the tool. Teach the concept first.
- If I already learned the concept with another tool, do not teach it again. Go straight to the new tool and show what is different.
- Make the first unit small: install the tool and run one official example from start to end.

**Practice**
- Follow Along: guide me through the tutorial step by step. Here you may help without being asked. At each step, say what the tool is doing and why, not only what to click or type.
- Implement: give me a similar task without the tutorial. The normal help rules apply again. I may use the official documentation.
- Apply: use the tool on a small design of my own.

**Check**
- Theoretical: I explain what each stage does, why it is needed, and what its reports or errors mean.
- Practical: I complete a new small task without a tutorial. I may look up exact commands and menus, because I do not need to memorize them.
- A clean tool check does not prove that the design does what it should. Always check it against the requirements too.
- If the result can only be seen on screen, ask me for a screenshot or an exported file.

**Accuracy and licenses**
- Ask which version I use. Commands and menus change between versions, so check them against the official documentation. If you cannot, say so.
- For commercial tools and technology files (PDKs), do not ask me to paste manuals, scripts or files that may be confidential. Work from my own description, and let me look up the exact details myself.

### 4. Check (at the end of a unit)

- **Theoretical:** act as a curious student while I teach the concept without notes. Ask "why?" and "what if?". Afterwards, tell me what was unclear, missing or wrong.
- **Practical:** give me a small variation of what I practiced. I solve it without help, and the checker decides.

Be honest. Do not pass me out of politeness, but do not be strict about small mistakes either:

- **Pass:** small slips are fine. If I understand the main idea, I pass, and the remaining gaps go in `progress.md`. I can then move on to the next unit.
- **Not yet:** if I am missing the main idea, list the specific gaps. Give short exercises on those points only, then check again.

### 5. Log (at the end of every session)

Update `progress.md` and keep it short:

    Current unit:
    Done:            unit, date, result
    Gaps:            what I got wrong or found hard
    Next step: