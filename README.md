# Final Project — Improve the Riverview Student-Services Agent

CSCI 395.32: AI Agents · Hunter College, CUNY · Fall 2026

Work in pairs. You are given the **Riverview College student-services agent**: a public chatbot that answers questions about courses and sections, office hours and appointments, and the college's published policies. It runs from end to end, and it answers many questions wrong. Your job is to make it better, with the techniques from this course that you choose. You then present what you built, why, and what your results show.

Riverview College is fictional. Its data and policies do not describe Hunter College or CUNY.

## Start here

1. Follow [`SETUP.md`](SETUP.md) to install the environment (about 15 minutes). The project runs locally, not in Colab.
2. Open `Final_Project_Riverview_Agent.ipynb` and run the setup check, its first code cell.
3. Read `data/README.md`: it states the rules every expected answer follows.
4. Work through the notebook in order.

## What is fixed, and what is yours

| Fixed | Yours |
|---|---|
| The data and the five policy documents | The design: one agent, a workflow, a router, or several agents |
| The model (`openai/gpt-4.1-mini`, temperature 0), `make_model()`, and `make_embeddings()` | Prompts and tool descriptions |
| The college's systems: three course tools and the appointment service | The tools the agent sees, including the two you write for offices and appointments |
| The answer format | How the policy documents are searched |
| Two limits per message: 16 model calls, and 4,000 tokens read by any one call | Checks, retries, and anything else in plain code |

Keep a copy of the original notebook, so you can reread the baseline after you change your system.

## What is in this folder

| File or folder | Contents |
|---|---|
| `Final_Project_Riverview_Agent.ipynb` | the notebook you complete and submit |
| `data/` | the Riverview data (`catalog.json`, `sections.json`, `offices.json`, `appointments.json`), the policy documents (`policies/`), the public cases (`public_cases.json`), and `README.md` with the rules |
| `Final_Project_Grading_Rubric.md` | how the code is scored |
| `Final_Project_Presentation_Guide.md` | how to present your project |
| `pyproject.toml`, `uv.lock`, `.python-version` | the environment definition, used by `uv sync` |
| `.env.example` | a template for your `.env` file with your OpenRouter key |
| `SETUP.md` | installation steps and troubleshooting |

Keep the notebook next to the `data/` folder: the notebook reads the data from there.

## What you submit

- The completed notebook, with its saved outputs, named after your team (for example `team_name.ipynb`).
- `results.json`, which the notebook writes in §10, renamed to match (for example `team_name_results.json`).

Do not submit your `.env` file or your API key.

## Using AI assistants

Use an AI assistant to learn: to explain a concept, a part of the baseline's code, an error message, or a trace you do not understand. Do not use it to do the project for you: do not give it this notebook or your system and ask it to complete, fix, or improve them. Write your system yourself. In the presentation you explain every part of it and why you chose it, and you answer questions about any part of your team's code. Describe how you used an assistant in §11 of the notebook.
