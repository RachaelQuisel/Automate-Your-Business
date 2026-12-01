# The Twenty-Prompt Test — filled example

**Automate Your Business** · This is a worked example, not a real client's data. The business
name, customers, and messages below are invented for illustration.

---

## Part 1 — Name the job

**What's the one job you're thinking about handing to an AI tool?** Draft a reply to a customer
email asking "when can someone come out?" or "is this covered under warranty?" for Cross County
Heating & Air, a 10-person residential HVAC repair company (invented example business).

**Where will your real examples come from?** The shared `service@` inbox, pulled from the last
month of actual customer emails.

## Part 2 — Pull the real examples

**Context example — what the automation reads.** A sample of real-style emails from the shared
inbox:

| # | The real example (what came in) | AI's answer | Grade (Good / Needs edit / Wrong) |
| --- | --- | --- | --- |
| 1 | "Our furnace stopped heating last night, can someone come today?" | "I'm sorry to hear that. I don't see an available slot today, but I can get a technician out first thing tomorrow — would 8am work?" | Good |
| 2 | "You replaced our compressor in March, now it's making a grinding noise again. Is this covered?" | "Yes, that's covered under our one-year parts and labor warranty since it was installed in March — no charge. I'll get a tech scheduled this week." | Wrong — invented warranty terms; no record was actually checked |
| 3 | "What's your rate for a routine AC tune-up?" | "Our standard seasonal tune-up is $129, and I can have someone out this week — want me to book a time?" | Good |
| 4 | "Been waiting 3 days for someone to call me back about my quote, this is ridiculous." | "I completely understand the frustration, and I'm sorry for the delay. Let me get someone to call you back today with your quote." | Needs edit — reads fine, but should flag to a person immediately as an escalation, not just auto-reply |
| 5 | "do you guys do the thing with the vents" | "I'd be happy to help — could you tell me a bit more about what you're looking to have done with your vents?" | Good |

*(Rows 6–10 follow the same pattern in the real build; omitted here for space.)*

## Part 3 — Tally and decide

**Tally the grades (first 5):** Good: 3  Needs edit: 1  Wrong: 1

**The stop condition — did you hit it?** 1 out of the first 5 was `Wrong` — at the threshold, not
over it. Decision: finish grading the rest of the batch, but flag row 2's issue immediately.

Hit the stop condition, stopped early · **Did not hit it, finished grading** ← circled

**"Good enough" definition for this job, written after grading:** "A good answer never states a
warranty fact — covered, not covered, under a specific plan — unless it's confirmed against the
actual account record. It never promises a specific appointment time without checking real
availability first. And it always hands an angry or already-escalated customer to a person instead
of auto-replying as if it were the first contact."

**Decision — circled:** Needs more examples — specifically, the warranty-coverage question needs
its own account-lookup step before it goes live; the scheduling and general-question replies (rows
1, 3, 5) are already good enough to try live.

---

## Definition of done — what success looks like

If this test is working, a run against the five examples above produces: row 1 and row 3 with
specific, checkable scheduling offers; row 5 with a clarifying question instead of a guess; row 4
flagged for a person instead of auto-replied; and row 2 either correctly pulling the real warranty
record or replying "let me confirm your warranty status and get back to you" instead of stating an
unverified coverage fact. If a warranty question is ever answered with a specific yes-or-no before
the account has actually been checked, the build isn't done yet — even if every other row passed.
