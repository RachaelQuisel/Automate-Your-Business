# The 10x Question

**Figure out what to hand to AI — and what to keep for yourself. On purpose, not by accident.**

*Filled-in example below — invented, for illustration only. Not a real client or business.*

---

## Part 1 — List your tasks

**Example: Maria, a solo marketing consultant.**

| # | Task |
| --- | --- |
| 1 | Formatting client invoices |
| 2 | Drafting the weekly client check-in email |
| 3 | Writing the first paragraph of a new-client proposal |
| 4 | Deciding what to charge a new client |
| 5 | Responding to a client upset about a missed deadline |
| 6 | Scheduling discovery calls |
| 7 | Writing LinkedIn posts about her work |
| 8 | Reconciling monthly expenses |

---

## Part 2 — Run each one through two questions

| # | A: 10x relevant? | B: Still learning or just reps? |
| --- | --- | --- |
| 1 | No | Just reps |
| 2 | No | Just reps |
| 3 | Yes | Just reps |
| 4 | Yes | Still learning |
| 5 | Yes | Still learning |
| 6 | No | Just reps |
| 7 | No | Just reps |
| 8 | No | Just reps |

---

## Part 3 — Sort into three columns

**Automate now**
(No on A, or Just reps on B)

Invoice formatting
Weekly client check-in email draft
Scheduling discovery calls
LinkedIn post first drafts
Expense reconciliation

**Protect for now**
(Yes on A, and Still learning on B)

Deciding what to charge a new client
Responding to an upset client

**Not sure yet**
(Everything else)

First paragraph of a new-client proposal — 10x-relevant, but she's written 100+ of these and has
a strong instinct. Worth testing an AI first draft she heavily edits, not publishing untouched.

---

## Part 4 — Pick one to build this week

**The task:** Drafting the weekly client check-in email

**The trigger (what starts it):** A client's record in the `Client Updates` table changes status
to `Needs Update`

**The first step (what it does):** Pull that client's notes field and a saved email template;
write a first-draft update into the `Draft` field

**What it will never do without a person checking first:** Move the record to `Approved to Send`
or send the email — that is always a manual click after Maria reads the draft

---

### Context example — what the automation reads

A sample `Client Updates` record, as the automation would see it (invented, for illustration):

> **Client:** Rivertown Dental (example client — not real)
> **Notes field:** "Launched the two new Instagram ad sets Tuesday. CTR up 0.4% vs last week.
> Waiting on their logo files for the postcard mailer before we can finalize design. No blockers
> on our end."
> **Template:** Weekly check-in — opens with a one-line win, states anything blocking progress,
> closes with the next concrete date.

---

### Definition of done — what the finished output looks like

The `Draft` field for Rivertown Dental now contains:

> Subject: Rivertown Dental — Weekly Update
>
> Hi team — quick update this week. The two new Instagram ad sets launched Tuesday and are
> already running about 0.4% higher click-through than last week's set. The one thing we're
> waiting on from your side: the logo files for the postcard mailer — once those land we can
> finalize the design within two business days. No blockers on our end otherwise. Talk soon,
> Maria.

A successful run means: the draft is specific (real numbers, real next step), reads like Maria
actually wrote it, and sits in `Draft` status untouched until she edits and approves it. If a run
ever produces a vague, generic-sounding paragraph with no real client detail in it, that's a
failed run — fix the template or the notes field, not the client relationship.

---

### If you only do one thing

Write down your "protect" list in ink, with one reason each. It's the list that stops drifting if
you never write it down.
