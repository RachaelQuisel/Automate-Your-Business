# AI Can Draft It. A Person Still Hits Send. — filled example

**Automate Your Business** · This is a worked example, not a real client's data. The business
name, people, and reviews below are invented for illustration.

---

## Part 1 — Name the channel

**Where does (or could) AI draft something that goes out under your business's name?** Replies to
new Google reviews for Maple Street Veterinary Clinic (invented example business, 10 people).

**Right now, does anything stop a draft from going out untouched?** No — right now the office
manager either replies by hand when she has time, or reviews sit unanswered for weeks.

## Part 2 — Name the approver

**Who is the one person who must read a draft before it's sent?** Denise, the office manager.

**Who is the backup, if that person is unavailable?** Dr. Osei, the clinic owner — only when
Denise is out for more than two business days.

**Is there any part of this that's ever allowed to skip review? If so, exactly what, and why?**
No, not yet. Every reply gets reviewed for now. Revisit this in three months once a pattern of
clean, simple 5-star drafts is visible.

## Part 3 — Build it

**Step 1 — Where does the draft land?** A `Draft reply` field on the `Reviews` table in Airtable.

**Step 2 — What status does every new draft start with?** `Needs review` — set automatically the
moment the AI step writes a draft, never anything else.

**Step 3 — What's the only action that lets it actually go out?** Denise (or Dr. Osei, as backup)
manually changing `Status` to `Approved`. A separate automation watches only for that exact value
and posts the reply.

## Part 4 — The stop condition

**What never gets to skip the person, no matter how urgent or how good it looks?** A 1-star
review never auto-posts a reply, even though it feels most urgent — it goes into the queue exactly
like every other review, and if anything, Denise is told to look at 1-star reviews first.

---

## Context example — what the automation reads

A sample of what lands in the `Reviews` table one morning:

| Review (excerpt) | Stars | Draft reply (AI) | Status |
| --- | --- | --- | --- |
| "Dr. Osei was so gentle with our anxious dog, thank you!" | 5 | "Thank you so much for trusting us with your pup — we're so glad the visit went smoothly! 🐾" | Needs review |
| "Waited 40 minutes past our appointment time with a sick cat. Not okay." | 1 | "We're sorry about the wait, and we understand how stressful that is with a sick pet. Could you email us at hello@maplestreetvet.example so we can make this right?" | Needs review |
| "Great prices on routine checkups." | 4 | "Thanks for the kind words — we appreciate you choosing Maple Street!" | Needs review |

## Definition of done — what success looks like

By the end of the day, Denise has opened the `Needs review` queue, read all three drafts, and
either approved them as-is or edited them first. The 1-star draft gets her attention first — she
tightens the wording and double-checks the email address before approving it. Nothing in the
`Reviews` table has a `Status` of `Approved` that Denise didn't set herself. If a reply is ever
found posted on Google that nobody remembers approving, the build isn't done — it means the
post-on-approval automation is watching for the wrong thing, or someone other than Denise or
Dr. Osei has permission to change `Status`.
