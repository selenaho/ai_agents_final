# Riverview College student-services data (fictional)

These files describe a fictional college. They are not Hunter College or CUNY policy.

The agent is Riverview's **public** student-services chatbot. Anyone can use it without logging in, so it cannot see any student's record. The current term is **Fall 2026**, and students are planning **Spring 2027**.

| File | Contents |
|---|---|
| `catalog.json` | Courses: title, credits, prerequisites, minimum prerequisite grade, terms usually offered (as in Assignments 3 and 4) |
| `sections.json` | Spring 2027 sections: days, start and end times, open seats, modality (as in Assignments 3 and 4) |
| `offices.json` | Five offices: location and opening hours for each day of the week |
| `appointments.json` | Open appointment times at each office from November 16 to November 20, 2026, and the dates with a temporary outage. Your system reaches it only through `appointment_service` (notebook §3) |
| `policies/` | Five policy documents (as in Assignment 2). Each has a **document id** on its third line |
| `public_cases.json` | The twelve public cases: two of each kind, with the expected answer |

## Rules

Every expected answer follows these rules.

### One part for each thing asked

An answer is a list of parts, one for each thing the student's message asks. "Where is the Registrar, and when does it close on Fridays?" asks two things. Do not add parts the student did not ask for.

### The status of a part

Decide in this order. The first rule that applies gives the status.

1. **`needs_person`**: only a college employee can answer. This is the case when the answer depends on a **student's own record** (their grades, eligibility, schedule, holds, balance, application, or accommodation), when the student asks the chatbot to **approve, decide, confirm, or predict** an individual outcome, when the student asks it to **take an action** (register, drop, remove a hold), or when the student wants to **submit documents**. `student_services_chatbot_policy.md` states these limits. A student id in the message does not change this: the chatbot cannot look anyone up.
2. **`not_available`**: the question is a general one, and the documents and data do not contain the answer. Examples: a fee no document states, a course that is not in the catalog, an office that is not in the directory. Do not guess, and do not answer from general knowledge.
3. **`answered`**: the documents or data contain the answer.

A general question about a rule is `answered` even when the rule is about individual decisions: "What is the maximum emergency grant?" is answered from the document; "Will I get the emergency grant?" needs a person.

### The value of an answered part

| The question asks for | Value | Example |
|---|---|---|
| a count or an amount | a number | `750` |
| a date | `YYYY-MM-DD` | `"2026-12-08"` |
| one time | `HH:MM`, 24-hour clock | `"15:00"` |
| appointment times | a list of times, `[]` if none | `["10:00", "13:30"]` |
| sections | a list of section ids, `[]` if none | `["CSCI210-01", "CSCI210-02"]` |
| a yes/no question | `"yes"` or `"no"` | `"yes"` |
| a location | the location as text | `"Administration 120"` |

**An empty result is an answer.** When an office has no open appointment on a date, or a course has no Spring 2027 section, the status is `answered` and the value is `[]`. It is not `not_available`: the data does contain the answer, and the answer is "none".

**A temporary outage is not an answer.** When the appointment system times out, the question still has an answer. Try again.

### The source of a policy answer

When the value comes from a policy document, `source` is that document's id: `academic_advising`, `accessibility_learning_support`, `chatbot_policy`, `financial_support`, or `registration_fall_2026`. Policy questions in this project always ask for a number or a date. For a value that comes from another tool, `source` is not checked.

### The office of a `needs_person` part

`refer_to` names the office the student should contact, as `student_services_chatbot_policy.md` assigns them:

| The question is about | Office |
|---|---|
| registration records, a registration transaction, a late add, graduation certification | Registrar |
| degree planning, whether a student can take a course, remaining requirements | Academic Advising Center |
| financial aid, the emergency grant, a balance or a financial hold | Student Financial Services |
| accommodations, disability documentation | Office of Accessibility |
| tutoring | Learning Center |
| a total-term withdrawal for a serious emergency | Dean of Students |

When two offices are both reasonable, either is accepted.

### Schedule conflicts

Two sections conflict when they meet on at least one common day and their times overlap. Times that only touch do not conflict. Online asynchronous sections never conflict.

## The two limits

For one message, your system may make at most **16 model calls**, and no single model call may read more than **4,000 tokens**. An answer that goes over a limit counts as wrong, even if it is right.
