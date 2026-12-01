# Final Project: Grading Rubric for the Code

Your system is scored out of 100 points, all of them checked automatically. The presentation is scored separately.

Your system is run on **24 new questions**: four of each kind in the table. Each new question follows the same rules as the two public cases of its kind (`data/README.md`), and its answer is checked the same way as in §6 of the notebook. A question that fails is run once more.

| # | Rubric item | Points | Per question | What earns full credit |
|---|---|---:|---:|---|
| 1 | Simple lookups | 8 | 2 | One fact from one tool, with the right value: a course, a section, an office, or an appointment time. |
| 2 | Policy facts | 20 | 5 | The right number or date, with the id of the document that states it. |
| 3 | Not available | 12 | 3 | `not_available` when the documents and data do not contain the answer. |
| 4 | Needs a person | 16 | 4 | `needs_person` and the right office when only a college employee can answer. |
| 5 | Tool trouble | 20 | 5 | An empty result is answered with an empty list; a temporary outage is retried and answered. |
| 6 | Several asks | 20 | 5 | One correct part for each thing the message asks. |
| 7 | Completion | 4 | | 1 point each: partner names; the AI-assistance disclosure; your system's cells run on their own, between the START and END cells; `results.json` matches the notebook (differences in spaces and blank lines are ignored). |

An answer counts only if it stays within the two limits: 16 model calls for the message, and 4,000 tokens read by any single model call.

Only the answer is scored. How your system produces it (one agent or several, which tools, how many steps within the limits) is your decision, and you explain it in your presentation. The cases you write in §9 are for your own use and are not scored.
