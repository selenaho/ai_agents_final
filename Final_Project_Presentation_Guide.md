# Final Project: Presentation Guide

The presentation is scored out of 14 points: 10 for your case study, 2 for your answers to questions, and 2 for your team's overview. It measures whether you understand the system you were given, the system you built, and what your results show. You must be able to explain and defend every design choice you made and the code that implements it, and to discuss your results.

## Format

- Your team has about 15 minutes. It starts with a short **overview** of your project, given together, about 2 minutes.
- Then each partner presents **one case study**, about 4 minutes, and answers one or two questions, about 2 minutes.
- Present from your notebook. Slides are not needed.
- Do not make model calls during the presentation. Before class, add cells **below the END cell** that print what you will show (traces, scorecards), run them, and save the notebook with their output.
- A partner may not answer for the other. If you work alone, you give a shorter overview (about 1 minute), then present one case study.

## The overview

Before the case studies, give the big picture in about 2 minutes:

1. **The baseline and how it fails.** In a sentence or two, what the baseline is, then its scorecard by kind (§6): which kinds of question it fails.
2. **What you fixed, and how.** For each failure you addressed, one line: the failure and your fix (for example, "outages ended the run: our appointment tool retries"). Mention what you tried that did not work, if anything.
3. **Where you ended up.** Your scorecard next to the baseline's (§8), on the public cases and on your own cases.

Keep it short: the details belong in the case studies. The overview is scored, and both partners get the same score for it (2 points).

## Choose your case study

A case study is **one question** that the baseline answers wrong, followed through from the baseline to your system.

1. Pick a **kind** of question that the baseline failed and that you worked on. The two partners pick different kinds.
2. Pick **one case** of that kind: a public case or one of your own.
3. Pick a kind where you made a decision. If your fix was short, be ready to say what else you could have done and why you did not.

## The five steps

Your case study has five steps. Each step is scored, and each takes about a minute.

| Step | What to show | What to say |
|---|---|---|
| **1. The baseline on your case** | `show_trace` of the baseline's record for your case, and the baseline's code (§5) | What the baseline does with this question, step by step: which tool the model calls and with what arguments, what the tool returns, and how the answer is formed. Point to the line of code behind each step. |
| **2. The failure** | The scorecard line, the problem message, and the place in the trace where it goes wrong | How you noticed the failure, and which step is the **first** one that goes wrong. Separate what you saw (the wrong answer) from why it happened (the cause in the code or the prompt). |
| **3. Your design choice** | Nothing new on screen, or a short list | At least **two** ways you could have fixed it, the one you chose, and why. An option you considered and rejected counts, even if it would not have worked; say why you rejected it. Name one thing your choice costs or risks: model calls, tokens, or another kind of question. |
| **4. Your implementation** | Your code (§7) and `show_trace` of your system's record for the same case | What each part of your change does, and where in the new trace the behavior is different from the baseline's. |
| **5. Your results** | The before-and-after scorecards for the public cases and for your own cases | What improved, with numbers. What still fails, or what got worse. Whether your own cases agree with the public ones. What you would try next. |

## Questions

After your case study you get one or two questions, depending on time. They can be about your case study, any part of your team's system (including the part your partner presented), or the project as a whole. Your answers are worth 2 points.

## How to prepare

- **Rehearse with the trace open.** Every claim in steps 1, 2, and 4 should have a line of a trace or a line of code you can point to.
- **Know the baseline's code.** Step 1 is about the system you were given, not the one you built. Read §5 again before you present.
- **Know your partner's part.** A question can be about any of your team's code.
- **Know the whole project.** A question can also be about the data, the provided code, or the baseline on any public case, not only the parts you changed.
- **Own what an assistant explained.** If an assistant explained something to you, make sure you can now explain it without it.
- **Bring cases of your own.** Step 5 needs before-and-after results on cases you wrote, not only the twelve public ones.
- **Be honest about what did not work.** A change that did not help, explained with evidence, can earn full credit in steps 2, 3, and 5. An improvement you cannot explain cannot.
