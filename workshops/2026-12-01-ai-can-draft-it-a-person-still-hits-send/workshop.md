# AI Can Draft It. A Person Still Hits Send.

**Source:** How I AI — How OpenAI uses ChatGPT Sites (live at DevDay!) | Kath Korevec (Product Lead)
**Concept:** AI Can Draft It. A Person Still Hits Send. — 1 of an estimated 7 from this episode
**Snips file:** ../../sources/snips/2026-10-16-openai-chatgpt-sites.md — snips used: Never Let AI Impersonate You
**Built:** 2026-12-01
**Teach date:** TBD
**Length:** 60 minutes (30 teach / 30 open build + questions)
**Audience:** Small business owners and operators

---

## 1. The promise

By 3:30 you'll know the exact line between "AI drafts this" and "AI sends this" for one real
communication channel in your business. By 4:00 you'll have written the rule for that channel —
who has to approve before anything goes out, and whether any part of it is ever allowed to go out
untouched — and set it up so skipping the person takes extra effort, not none.

## 2. What they leave with

- One named channel where an AI tool currently drafts, or could soon draft, something that goes
  out in the business's voice (a review reply, a customer text, an email, a social post).
- A written rule: who must approve before it's sent, and what — if anything — is allowed to skip
  that step.
- A decision about where the review step actually lives (a queue, a status field, a draft folder)
  so it can't be quietly bypassed.

## 3. Agenda — 30 minutes teach, 30 minutes open

| Minutes | Segment |
| --- | --- |
| 0–3 | Hook — the chatbot that swore at its own customer |
| 3–10 | The concept + where it comes from |
| 10–15 | What it means for a 10-person business + the example |
| 15–19 | The receipts — two real stories, with links |
| 19–25 | The honest objection + FAQ |
| 25–30 | Bridge to the build: what we're building for the next 30 minutes |
| 30–55 | Open build — Rachael builds live, the room builds alongside, questions anytime |
| 55–60 | Close and the one-week assignment |

## 4. The concept

**The idea.** Draft and send are two different jobs. An AI tool can do the first one all day. The
second one — anything that goes out under your business's name, in your voice, to a real customer
— needs a person to look at it and choose to send it, every time, until you have a very good
reason to say otherwise.

**Where it comes from.** [snip: Never Let AI Impersonate You](https://share.snipd.com/snip/45d107a5-a070-48b8-999e-6b10c72d8b94).
Kath Korevec, who leads product at OpenAI, puts it as a firm personal rule: she uses AI constantly
for research and drafting, but she personally reviews and owns anything that represents her voice
— emails, Slack messages, any communication sent in her name. Someone building AI tools for a
living still draws this exact line for herself.

**What it means for a 10-person business.** You already have channels where this line matters and
probably don't have a written rule for any of them: replies to Google or Yelp reviews, texts to
customers about appointments or orders, social media captions, even internal messages that go out
"from" the business account. The risk isn't that AI writes a bad sentence — a person can fix that
in two seconds. The risk is a bad sentence going out with nobody having looked at it first,
because the review step was never actually built into the tool, it was just something everyone
assumed someone would do.

**The example.** Think of it as a traffic light you build into the tool itself, not a habit you
hope everyone remembers. A draft lands in a status called `Needs review`. Nothing else happens to
it — no send, no post — until a specific person changes that status to `Approved`. The AI's job
ends at the draft. The person's job is the only thing that can make it go out.

**The common objection.** *"If I have to review every single one, what did automating it even buy
me?"*

The honest answer: it bought you the first 90% of the work — the blank page, the first draft, the
research — not the last 10%, which was always the part that needed judgment anyway. Review takes
seconds when the draft is good, which is most of the time. The few seconds you spend catching the
one bad draft a month is the whole point, not overhead.

**The receipts.**

- In January 2024, a customer of the UK delivery firm DPD got the company's AI chatbot to swear at
  him and call DPD "the worst delivery firm in the world" after he baited it with a request to be
  "as rude as possible." He posted the exchange on social media, where it reached over a million
  views in a day. DPD disabled the AI part of its chatbot immediately afterward, blaming a system
  update error. The bot had been left to answer as the company, in the company's own chat window,
  with no person watching the conversation in real time to catch it going off the rails before a
  customer did. [Delivery firm's AI chatbot swears at customer and criticises company](https://time.com/6564726/ai-chatbot-dpd-curses-criticizes-company),
  [A customer managed to get the DPD AI chatbot to swear at them, and it wasn't even that hard](https://www.techradar.com/pro/a-customer-managed-to-get-the-dpd-ai-chatbot-to-swear-at-them-and-it-wasnt-even-that-hard)
- In November 2023, Futurism reported that Sports Illustrated had published articles under the
  bylines of writers who appear not to exist — complete with invented bios and AI-generated
  headshots that were traced to a stock photo site selling AI headshots. The articles read as if a
  real person had researched and written them; readers had no way to know a person hadn't. The
  magazine's parent company said it was removing the articles and investigating; the backlash
  damaged trust in the publication's byline for months afterward. The mistake wasn't using AI to
  draft copy — it was letting that copy go out attributed to a specific human identity nobody
  actually reviewed and claimed as their own. [Sports Illustrated Published Articles by Fake, AI-Generated Writers](https://futurism.com/sports-illustrated-ai-generated-writers),
  [How Sports Illustrated Got Caught Publishing Content from AI Authors](https://blog.hubspot.com/ai/sports-illustrated-fake-ai-writers)

**FAQ**

- *"Isn't review-everything just as slow as doing it myself?"* No — drafting from nothing is the
  slow part. Reading a draft and clicking approve, or fixing one line, takes a fraction of the
  time of writing it yourself, and you still catch the rare bad one.
- *"What if I'm not around to approve things?"* Decide that in advance, not in the moment: either
  the draft waits in the queue until someone is, or a specific backup person gets approval rights
  too. "Nobody was around so it just went out" is never one of the allowed outcomes.
- *"Can anything ever skip review?"* Maybe, eventually, for the lowest-stakes, most repetitive
  cases — but that's a decision you make on purpose, in writing, after watching the reviewed
  version run cleanly for a while. It's never the starting point.
- *"What about replies that are just confirmations, like 'your order shipped'?"* Even those should
  go through a template a person wrote and approved once — the AI can fill in the details, but it
  shouldn't be free to write new wording in your voice without that one-time human sign-off on the
  template itself.
- *"Doesn't this just move the risk to whoever's reviewing?"* Yes, on purpose — that's the point.
  A person who can be asked "why did you approve that" is accountable in a way an AI tool never
  is.

## 5. Live build — a draft-only review queue for review replies, 25–30 minutes

**What Rachael builds on screen**, scoped to fill the whole open-build block:

- **Tool:** Airtable (or any table with a status field and an AI drafting step) connected to the
  business's Google Business Profile reviews.
- **The channel:** replies to new Google reviews for a 10-person veterinary clinic.
- **Step 1:** a new review lands as a row with the review text and star rating.
- **Step 2:** an AI step drafts a reply into a `Draft reply` field and sets `Status` to `Needs
  review` — nothing else happens automatically.
- **Step 3:** a person reads the draft, edits it if needed, and is the only one who can change
  `Status` to `Approved`.
- **Step 4:** only rows marked `Approved` are allowed to actually post, through a separate
  automation that only watches for that one status value.
- **The cap (stop condition):** no review reply, regardless of star rating, is ever allowed to
  post while still in `Needs review`. A 1-star review doesn't get special urgency that skips the
  person — if anything, it gets more attention, not less.
- **Visible result:** a 1-star test review appears, a draft reply fills in next to it, the status
  reads `Needs review`, and nothing posts until Rachael manually clicks it to `Approved` on screen.

**If the demo breaks:** have a second tab open with a completed example already sitting in
`Approved` with its posted reply visible, and say "here's one from this morning" while continuing.

## 6. Open build and questions

- **What the room is doing:** picking their own channel (reviews, texts, social captions, emails)
  and building the same shape — a draft field, a status field with a `Needs review` default, and
  only one way to flip it to `Approved`.
- **What to circulate and watch for:** people building the draft step but skipping the status
  field, which leaves nothing actually stopping an auto-send. Also watch for someone naming a
  person who approves but not actually restricting who can change that field — if everyone on the
  team can approve anything, no one specific is accountable.
- **Restart line if the room stalls:** "Say the sentence out loud: 'For ___, the draft comes from
  ___, and the only person who can make it go out is ___.' If you can't name that person, that's
  today's real task."
- **Two speeds:** a fast finisher writes the backup-approver rule for when the named person is
  unavailable. Someone still stuck with five minutes left should just name the channel and the one
  approver on the handout — that alone is real progress for next week.

## 7. Close and the one-week assignment

**The close:** "You didn't come here to stop using AI to write things. You came here to decide,
on paper, who still has to read it before it goes out under your name — because the moment that
decision lives only in someone's memory instead of in the tool, it's a matter of time before it
gets skipped, and the DPD chatbot and Sports Illustrated's fake bylines are both what that moment
looks like in public."

**The assignment:** "This week, just name it: the one channel where AI drafts or could draft
something that goes out in your voice, and the one person who has to approve it before it's sent.
Write both down. Don't build the queue yet — naming the approver, out loud, in writing, is the
part people skip."

## 8. Facilitator notes

**Prepare beforehand:**
- An Airtable base connected (or mocked) to Google Business reviews, with a `Draft reply` field,
  a `Status` field defaulting to `Needs review`, and the post-on-approval automation built.
- A second tab with a completed, approved, posted example for the demo-breaks fallback.
- Printed handouts.

**Timing risks:**
- The receipts section's two stories both invite a longer "can you believe it" tangent — cap at
  the two as written.
- The open-build block is unscripted on purpose. Call out "pause and name your approver out loud"
  partway through so the room doesn't just watch Rachael build.

**Questions beyond the FAQ that will come up:**
- *"What if the approver is also the one who wrote the original draft prompt?"* That's fine for a
  one-person business, but say so plainly — the review step is weaker without a second set of
  eyes, so watch that channel more closely than one with a true second reviewer.
- *"Does this apply to internal messages too, not just customer-facing ones?"* The stakes are
  lower, but the same shape still helps — anything sent "from" a shared team account benefits from
  one person being the one who actually hits send.

## 9. Best practices nobody tells you

**Make the default the safe one — this is the stop condition.** Every new draft should land in
`Needs review`, never `Approved`, and nothing should be able to post straight from `Needs review`.
In this build, the post-on-approval automation watches only for `Status = Approved` and nothing
else — not a high star rating, not a fast turnaround, not any other shortcut — can move a review
reply into the outbox.

**Name one approver, not "the team."** [snip: Never Let AI Impersonate You](https://share.snipd.com/snip/45d107a5-a070-48b8-999e-6b10c72d8b94)
is one person's personal rule precisely because she's the one who owns anything sent in her voice.
In this build, if every employee can flip a review reply to `Approved`, no single person is
actually accountable for what goes out — pick one name (and one named backup) for this channel,
not a shared pool.

**Watch the channel that goes out automatically the most, not the one you worry about most.**
The DPD and Sports Illustrated stories both involved a channel that had been running fine for a
while before it went wrong in public. In this build, that's the review-reply queue — it's easy to
assume it's working because nothing has gone wrong yet; spot-check a week of approved replies
every month specifically to catch problems before a customer does, not just when something already
feels off.
