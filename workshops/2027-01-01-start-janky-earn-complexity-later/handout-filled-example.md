# Run It Janky First — filled example

> **This is an invented example.** The business, the people, the addresses, and the messages below
> are made up to show what a finished handout looks like. They are not a real client's data.

The example business is Greenline Yard Care, a six-person landscaping company. The owner, Sam,
spends the day in the truck. The job on this page is the callback list.

---

## Part one: the job

1. **The job, in one sentence:** Keep one list of every customer who asked for a callback, a
   quote, or an extra look, so none get lost between the truck and the office.
2. **Where those scraps come from today:** Phone calls while driving, texts, customers flagging
   Sam down at the curb, and a sticky note the crew leaves on the dashboard.
3. **What one finished item looks like:** Name · address · what they want · best time to reach
   them · how to reach them · date asked.

## Part two: capture

4. **My capture method:** back-tap shortcut (double-tap the back of the phone starts dictation),
   plus a photo for anything handwritten.
5. **Tested from the lock screen:** yes.

## Part three: the one list

6. **Master copy:** a Google Doc named `callbacks`.
7. **Headings:** Waiting · Scheduled · Done.

## Part four: the standing instructions

Saved as the project instructions for a helper named "Callback list":

```
You keep Sam's callback list for Greenline Yard Care.
An item is any customer asking for a callback, quote, or extra look.
For each item, pull out: name, address, what they want, best time, how to reach them, date asked.
File new items under Waiting. Move items only when Sam says so.
Never delete or merge an item on your own. If two items look like the same person, ask.
If an item has no name or no way to reach the person, put it under "Needs info" and ask Sam.
If the number of items goes down without Sam saying "done", stop and say which item is missing.
Never write card numbers, gate codes, or alarm codes into the list.
Every time, return the full updated list under the three headings, then one line: what changed.
```

8. **What counts as an item:** a customer asking for a callback, quote, or extra look.
9. **Fields:** name, address, what they want, best time, how to reach them, date asked.
10. **Never on its own:** delete, merge, or move an item; write down codes or card numbers.
11. **Stops and asks when:** no name, no way to reach them, two items look like the same person,
    or the item count drops without a "done."
12. **Returns every time:** the full list under three headings, plus one line of what changed.

## Part five: five real items

| # | How it came in | Filed right? | What went wrong |
| --- | --- | --- | --- |
| 1 | Voice | Yes | — |
| 2 | Voice | Yes | Heard "Birch" as "Burch"; fixed by saying the street again |
| 3 | Screenshot of a text | Yes | — |
| 4 | Photo of crew's sticky note | No | No phone number on the note — went to "Needs info," as it should |
| 5 | Voice | Yes | — |

## Part six: the end-of-day check

13. **What I say:** "Here's what I actually did today: called Alvarez, booked her hedge quote for
    Thursday at 9. Texted Okafor, no answer. Didn't get to the Chen sprinkler."
14. **What it hands back:** Alvarez moved to Scheduled. Okafor stays in Waiting with "texted
    Jan 4, no answer." Chen stays in Waiting and is flagged as two days old. One question about
    the sticky-note item.

## Part seven: the graduation rule

15. **Build it properly only if:** I used it at least 5 of 7 days, and it caught at least one
    callback I'd have dropped.
16. **Kill it if:** I skip three days in a row, or I find myself keeping the fuel-receipt notes
    "just in case."
17. **First connection if it graduates:** voice notes go straight into the list without pasting.

## Seven-day log (first three days shown)

| Day | Used it? | Items captured | Caught something I'd have dropped? | What broke |
| --- | --- | --- | --- | --- |
| 1 | Yes | 6 | Yes — Okafor, asked at the curb | Street name misheard once |
| 2 | Yes | 4 | No | Started a new chat; pasted the list back in |
| 3 | Yes | 7 | Yes — crew's sticky note | — |

---

## Context example — what the helper reads

*(Invented.)* A voice note, dictated from the truck on January 4:

> "Callback. Maria Alvarez, fourteen Birch Lane. Wants a quote on the back hedge, the tall one by
> the fence. Prefers mornings. Her cell is the one on the last invoice, five five five, two one
> oh, four four eight one."

Plus a photo of the crew's sticky note: *"Lady at 22 Oak asked about sprinkler — said come by."*

## Definition of done — what the finished output looks like

*(Invented.)* After the voice note and the photo, the helper returns:

> **Waiting**
> - Maria Alvarez · 14 Birch Ln · quote, back hedge by the fence · mornings · cell 555-210-4481 · asked Jan 4
> - D. Okafor · 9 Elm Ct · fall cleanup quote · any time · text 555-310-7720 · asked Jan 3
> - Chen · 31 Maple Dr · sprinkler head broken by the driveway · afternoons · call 555-402-1189 · asked Jan 2
>
> **Needs info**
> - Unknown name · 22 Oak · sprinkler look · no phone number — who took this one?
>
> **Scheduled**
> - (none)
>
> **Done**
> - (none)
>
> *What changed: added Alvarez to Waiting; added 22 Oak to Needs info (no name, no number).*

A run succeeded if: every item is under one heading, every Waiting item has a name and a way to
reach them, nothing disappeared since the last list, and the last line says what changed.
