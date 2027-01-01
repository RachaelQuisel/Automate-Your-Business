# Processed episodes

One row per **workshop** built — not per episode. A single episode now yields several workshops
(one per concrete concept), so the same Gmail message ID appears more than once as its episode
gets mined for different concepts on different days. `Concept` names which one each row covers.

The routine reads this and the `Used in` field on every snip in `sources/snips/` before picking
a concept. A snip's `Used in` field is a list — a snip can be cited in more than one workshop.
An episode is exhausted (no longer a source for new workshops) only once at least 90% of its
snips have each been cited in two or more workshops. See `CLAUDE.md` Step 1 and Step 3.

Append-only. Newest at the bottom.

**2026-12-15 note for the next merge:** this run found two older, still-unmerged branches
(PR #5 `claude/hopeful-ramanujan-hvnwl8`, "The 60-20-20 Build," Slack-posted as Workshop 08 on
2026-11-15; PR #6 `claude/hopeful-ramanujan-g1eviw`, "AI Can Draft It. A Person Still Hits Send.,"
Slack-posted as Workshop 09 on 2026-12-01) that had each independently archived
`2026-11-10-anne-of-brittany.md`, a Salesforce M&A snips file, and a Tulsee Doshi "PMs valuable
again" snips file — this run archived the same three episodes again today under its own
filenames (`2026-11-10-anne-of-brittany.md` collides by name; the Salesforce and Doshi files use
different names). No duplicate workshop was built from any of the three — today's workshop
("The 10x Question") comes from a brand-new 2026-12-15 episode no other branch has touched.
**Whoever merges should dedupe the `sources/snips/` files for these three episodes across PR #5,
#6, and this branch before any of them lands on `main`,** and should check whether Workshop 08's
Doshi citations need to be merged into whichever Doshi snips file survives.

| Built | Show | Episode | Gmail message ID | Concept | Snips cited | Workshop |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-09-30 | Lenny's Podcast: Product | Why companies are becoming a series of loops \| Anish Acharya (a16z) | `1a0ca56e2e758bc1` | (pre-dates per-concept tracking) | 7 of 14 | `workshops/2026-09-30-the-loop-audit` |
| 2026-09-30 | Lenny's Podcast: Product | How we built Grok Bot in a month \| Roman Ugarte (SpaceXAI) | `1a0ca2d95582bf0b` | (pre-dates per-concept tracking) | 10 of 17 | `workshops/2026-09-30-the-colleague-audit` |
| 2026-10-01 | Super Data Science: ML & AI | 1024: In Case You Missed It in August 2026 | `1a0a0b550e180e54` | (pre-dates per-concept tracking) | 10 of 11 | `workshops/2026-10-01-the-proof-audit` |
| 2026-10-13 | Lenny's Podcast: Product | OpenAI's Head of ChatGPT: We're entering a new era of AI (again) \| Tibo Sottiaux | `1a10ca55f2a41555` | Standing Watch | 3 of 10 | `workshops/2026-10-13-the-standing-watch` |
| 2026-10-15 | How I AI | Jev: 8 real use cases for the fastest, cheapest model I've ever used \| John Lindquist | `1a13a4c9edf357fa` | The Sorting Line | 5 of 11 | `workshops/2026-10-15-the-sorting-line` |
| 2026-12-15 | How I AI | How to turn Claude Code into your personal life operating system \| Hilary Gridley | `1a279b15941fc7ae` | The 10x Question (the 10x impact test + the learning-curve check for deciding what to automate) | 2 of 12 | `workshops/2026-12-15-the-10x-question` |
| 2027-01-01 | How I AI | How to turn Claude Code into your personal life operating system \| Hilary Gridley | `1a279b15941fc7ae` | Run It Janky First (start with the jankiest workable version — capture by voice/photo, one AI chat, one plain list — and connect nothing until it passes a one-week graduation rule) | 5 of 12 (1, 2, 3, 6, 7) | `workshops/2027-01-01-start-janky-earn-complexity-later` |

## Episodes archived, with mining status

Every episode whose snips are archived in `sources/snips/`, regardless of whether a workshop has
been built from it yet. This is what Step 3 scans each run — not just the newest Gmail search.

| Email date | Show | Episode | Gmail message ID | Snips file | Status |
| --- | --- | --- | --- | --- | --- |
| 2026-08-13 | The a16z Show | Sam Altman on Sora, Energy, and Building an AI Empire | `19ff8f685e56df2c` | `2026-08-13-sam-altman-sora-energy-ai-empire.md` | Not yet mined |
| 2026-09-04 | Lenny's Podcast: Product | How to close $100K+ enterprise deals, step by step \| Jen Abel | `1a06e9bf4b55c04c` | `2026-09-04-jen-abel-enterprise-deals.md` | Not yet mined |
| 2026-09-14 | Super Data Science: ML & AI | 1024: In Case You Missed It in August 2026 | `1a0a0b550e180e54` | `2026-09-14-super-data-science-august-recap.md` | 1 workshop built; 1 of 11 snips still at zero citations |
| 2026-09-22 | Lenny's Podcast: Product | Why companies are becoming a series of loops \| Anish Acharya (a16z) | `1a0ca56e2e758bc1` | `2026-09-22-series-of-loops.md` | 1 workshop built; 7 of 14 snips still at zero citations |
| 2026-09-22 | Lenny's Podcast: Product | How we built Grok Bot in a month \| Roman Ugarte (SpaceXAI) | `1a0ca2d95582bf0b` | `2026-09-22-grok-bot-in-a-month.md` | 1 workshop built; 7 of 17 snips still at zero citations |
| 2026-10-03 | The a16z Show | The Personal Agent Race Is Here \| Anish Acharya & David Pawlan | `1a0ff9bc1b066061` | `2026-10-03-personal-agent-race.md` | Not yet mined — 6+ strong themes identified |
| 2026-10-03 | The Vergecast | Dots get up in Muse's business | `1a100d80f5cf4aba` | `2026-10-03-dots-get-up-in-muses-business.md` | Not yet mined — mostly off-topic for this audience; a few usable themes |
| 2026-10-05 | Lenny's Podcast: Product | OpenAI's Head of ChatGPT: We're entering a new era of AI (again) \| Tibo Sottiaux | `1a10ca55f2a41555` | `2026-10-05-chatgpt-new-era-of-ai.md` | 1 workshop built (Standing Watch); 5+ more concepts identified, unbuilt |
| 2026-10-13 | How I AI | OpenAI Dev Day 2026: The releases that actually matter | `1a13781b209b24dc` | `2026-10-13-openai-dev-day-2026.md` | Not yet mined — mostly a product-release rundown, thin on owner-actionable concepts |
| 2026-10-13 | How I AI | How Grok Bot designers use AI agents to build personal sites and product prototypes \| John Bai & Peng Zheng | `1a13772dce7ef82f` | `2026-10-13-grok-bot-designers-build-prototypes.md` | Not yet mined — 4+ themes identified (start-small building, trash-can prototyping, one-bot-one-job, teaching bots to recover) |
| 2026-10-14 | How I AI | Jev: 8 real use cases for the fastest, cheapest model I've ever used \| John Lindquist | `1a13a4c9edf357fa` | `2026-10-14-jev-fastest-cheapest-model.md` | 1 workshop built (The Sorting Line); 6 of 11 snips still at zero citations |
| 2026-10-14 | David Senra | Creating Muse: The Fastest-Growing AI Product Since ChatGPT \| Alexandr Wang, Meta | `1a13a3d73a5d8b15` | `2026-10-14-creating-muse-ai-product.md` | Not yet mined — 4+ themes identified (trust builds in small bets, reliability over demo speed, show the benefit not the tech) |
| 2026-10-14 | The a16z Show | The Top 100 Consumer AI Apps: Who's Actually Paying? | `1a13a837527a0a32` | `2026-10-14-top-100-consumer-ai-apps.md` | Not yet mined — mostly market data; 2 themes with an owner angle (build durable value, go deep not broad) |
| 2026-10-14 | Hard Fork | A.I. Agents: Cute, Cuddly and Maybe Catastrophically Dangerous? | `1a13a67652d6c529` | `2026-10-14-cute-cuddly-catastrophically-dangerous-agents.md` | Not yet mined — one strong theme (what you hand an agent the keys to), rest is macro AI-safety/policy |
| 2026-10-14 | All-In with Chamath, Jason, Sacks & Friedberg | GPT-6 Hits AGI? Tech Euphoria 2.0, SF Mansion Shortage, NYC Bans AI in Schools & Venezuela Oil Deal | `1a13ab8e98d3325f` | `2026-10-14-gpt-6-agi-and-euphoria.md` | Not yet mined — mostly macro markets/policy/geopolitics; one usable theme (don't mistake a security bug for a rogue agent) |
| 2026-10-14 | Lenny's Podcast: Product | How we restructured Airtable's entire org for AI \| Howie Liu (co-founder and CEO) | `1a13b0c5244fd560` | `2026-10-14-airtable-reorg-for-ai.md` | Not yet mined — 7+ themes identified (protect time to experiment, prototype not spec, low-hanging fruit first) |
| 2026-11-10 | The a16z Show | Inside Salesforce's $100 Billion M&A Playbook \| John Somorjai | `1a1c47cdc34bb565` | `2026-11-10-salesforce-ma-playbook.md` | Not yet mined — enterprise-scale M&A content, almost no small-business angle |
| 2026-11-10 | Stuff You Missed in History Class | Anne of Brittany | `1a1c5125a6117812` | `2026-11-10-anne-of-brittany.md` | Not minable — pure history, no AI/automation content |
| 2026-11-13 | Lenny's Podcast: Product | Why PMs are suddenly valuable again \| Tulsee Doshi (Head of Product, Gemini) | `1a1d690844e605f3` | `2026-11-13-pms-valuable-again-doshi.md` | Not yet mined — 4 themes identified (close the context gap, judge a few examples before scaling, protect time to build the habit, ask the question before every recurring task) |
| 2026-12-02 | Dwarkesh Podcast | AI researchers debate what we should do next – Daniel Kokotajlo and Ege Erdil | `1a235e2e144cfd78` | `2026-12-02-ai-researchers-debate-next.md` | Not minable — AI safety/governance macro debate, no owner-actionable content |
| 2026-12-02 | How I AI | Claude Fable 5.2 review: fast, creative, and finally not annoying | `1a23636213d2c3d0` | `2026-12-02-claude-fable-5-2-review.md` | Not yet mined — thin; 2 themes identified (give the model your taste, pause for a human checkpoint) |
| 2026-12-02 | Hard Fork | How A.I. Is Transforming Mathematics | `1a23619b51b90b7a` | `2026-12-02-ai-transforming-mathematics.md` | Not minable — academic math/AI research discussion, no owner-actionable content |
| 2026-12-02 | The a16z Show | From the Telephone to Modern Computing \| James Gleick | `1a2367b27964fe3e` | `2026-12-02-telephone-to-modern-computing.md` | Not minable — technology history, no AI/automation content |
| 2026-12-02 | The a16z Show | How Fast Should We Build Superintelligence? \| Nick Bostrom | `1a2364264d82059e` | `2026-12-02-superintelligence-nick-bostrom.md` | Not minable — AI-safety philosophy macro debate, no owner-actionable content |
| 2026-12-02 | Lenny's Podcast: Product | First principles: What it takes to be a great product manager in the AI era \| Sherif Mansour | `1a236277e54a64d4` | `2026-12-02-pm-first-principles-mansour.md` | Not yet mined — 4 themes identified (close the context gap, direction is the bottleneck, tool is only as good as the knowledge behind it, add the agent to the workflow you have) |
| 2026-12-02 | Hard Fork | The Jensen Huang Affair | `1a236bd9ff4a9dfd` | `2026-12-02-jensen-huang-affair.md` | Not minable — corporate governance/geopolitical drama, no owner-actionable content |
| 2026-12-02 | Hard Fork | Are We in an A.I. Bubble? We're About to Find Out. | `1a236a3bddbd312d` | `2026-12-02-ai-bubble-hard-fork.md` | Not yet mined — mostly macro finance; 2 themes identified (measure the outcome not the activity, notice when you've quietly outsourced judgment) |
| 2026-12-02 | Modern Wisdom | How War Shaped Human Evolution - David Geary - #1172 | `1a237b55aa05bc3d` | `2026-12-02-how-war-shaped-evolution.md` | Not minable — evolutionary anthropology, no AI/automation content |
| 2026-12-08 | Lenny's Podcast: Product | Coding is solved—now what do we do? \| Simon Willison | `1a2538cd9974806f` | `2026-12-08-coding-is-solved-willison.md` | Not minable — cybersecurity/frontier-research macro commentary, no owner-actionable content |
| 2026-12-08 | The a16z Show | Sam Altman: "We're on the Eve of the Singularity" | `1a255375600f8e94` | `2026-12-08-sam-altman-eve-of-singularity.md` | Not minable — macro futurism/philosophy, no owner-actionable content |
| 2026-12-10 | Claude AI Genius Podcast | Getting Claude Projects to Deliver World-Class Outputs Forever | `1a26207d161929f5` | `2026-12-10-claude-projects-world-class-outputs.md` | Not yet mined — only 3 snips, 2 with no extracted content; 1 theme identified (train the tool on your best work) |
| 2026-12-11 | Lenny's Podcast: Product | Inside tech's fastest-growing role: Why everyone is hiring forward deployed engineers \| Jack Gaul | `1a26292e8e057cc9` | `2026-12-11-forward-deployed-engineers.md` | Not yet mined — thin; 1 theme identified (diagnose the real ask before building it) |
| 2026-12-13 | Latent Space: The AI Engineer Podcast | Inside Lovable: Engineering the $13B Vibe Coding Machine — A Latent Space × Syntax.fm Special | `1a26e43466c421e8` | `2026-12-13-inside-lovable-vibe-coding.md` | Not yet mined — 5 themes identified (nontechnical builders are the real market, verify before you scale, opinionated defaults beat a blank page, route the easy stuff to the cheap model, build for what works today) |
| 2026-12-14 | The Vergecast | The Muse Charm is not as silly as it looks | `1a27325b5be678ef` | `2026-12-14-muse-charm-not-silly.md` | Not yet mined — mostly consumer hardware; 1 theme identified (agents still need a reliable system underneath) |
| 2026-12-14 | Big Technology Podcast | AI Buildout in Trouble?, Sam Altman's Future, Dario Unleashed | `1a273f35373feb6e` | `2026-12-14-ai-buildout-in-trouble.md` | Not minable — AI infrastructure finance and geopolitics, no owner-actionable content |
| 2026-12-15 | The Vergecast | What data centers really do to the environment | `1a279187ef192297` | `2026-12-15-data-centers-environment.md` | Not minable — environmental/infrastructure policy journalism, no owner-actionable content |
| 2026-12-15 | The Vergecast | AI gadgets are coming, and other tech predictions for 2027 | `1a27934c1add3064` | `2026-12-15-ai-gadgets-tech-predictions-2027.md` | Not yet mined — mostly consumer/macro predictions; 1 theme identified (back-office automation is coming first) |
| 2026-12-15 | Latent Space: The AI Engineer Podcast | How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson & Omar Sanseviero | `1a27941b85de6c57` | `2026-12-15-gemini-4-deepmind-frontier.md` | Not minable — deep model-training/alignment research, no owner-actionable content |
| 2026-12-15 | The AI Daily Brief: Artificial Intelligence News and Analysis | How to Deslopify Your AI | `1a2796b34765090d` | `2026-12-15-deslopify-your-ai.md` | Not yet mined — 3 strong themes identified (protect the reader's time, teach AI your taste, build review checkpoints) |
| 2026-12-15 | The a16z Show | Mark Hyman's Guide to Living Longer and Staying Strong | `1a2798724dcd629e` | `2026-12-15-mark-hyman-living-longer.md` | Not minable — personal health/longevity content, no AI/automation content |
| 2026-12-15 | How I AI | How to turn Claude Code into your personal life operating system \| Hilary Gridley | `1a279b15941fc7ae` | `2026-12-15-claude-code-personal-life-os.md` | 2 workshops built (The 10x Question; Run It Janky First); 7 of 12 snips cited once, 5 still at zero citations (4, 5, 10, 11, 12) |
| 2026-12-16 | The Vergecast | The $8 million AI music scam | `1a280b801b11f94c` | `2026-12-16-8-million-ai-music-scam.md` | Not yet mined — mostly fraud journalism; 1–2 owner themes (fake activity hides in small amounts) |
| 2026-12-16 | The Peter Attia Drive | #360 ‒ How to change your habits \| Charles Duhigg | `1a27c27f6da1c4e3` | `2026-12-16-how-to-change-your-habits.md` | Not yet mined — habit science; 2 themes with an automation angle (automated nudges and rewards, automate the small decisions) |
| 2026-12-25 | Machine Gods | Which Chatbot Is the Best Secret Santa? + Updates on Jensen, Math and Meta | `1a2aca722c54db0d` | `2026-12-25-best-chatbot-secret-santa.md` | Not yet mined — 2 themes (get your business into AI recommendations, check that suggestions exist) |
| 2026-12-25 | My First Million | 7 criminally overlooked ideas from Japan ft. Steph Smith | `1a2ac8a4f97d7687` | `2026-12-25-overlooked-ideas-from-japan.md` | Not yet mined — business ideas, little automation content |
| 2026-12-25 | Dwarkesh Podcast | Responding to objections to recursive self-improvement | `1a2ac5469474f235` | `2026-12-25-objections-recursive-self-improvement.md` | Not yet mined — mostly AI-research macro; 2 themes (automate the 90%, keep the hard 10%; scope the job like a department) |
| 2026-12-26 | Big Technology Podcast | 2026 In Review: It Really Was The Year Of Agents! | `1a2b179d81db8d8b` | `2026-12-26-2026-year-of-agents.md` | Not yet mined — mostly low actionability; 1–2 themes (describe the job in plain English) |
| 2026-12-26 | Hard Fork | The Chips at the Center of Everything | `1a2b160d067be63d` | `2026-12-26-chips-center-of-everything.md` | Not minable for this audience — chip industry; weak single-supplier-risk theme only |
| 2026-12-26 | Lenny's Podcast: Product | A grounding conversation on what AI is not changing \| Jeff Patton | `1a2b18939e557d66` | `2026-12-26-what-ai-is-not-changing.md` | Not yet mined — strong; 5+ themes (diagnose before you automate, one shared glossary for people and agents) |
| 2026-12-26 | The AI Daily Brief | The AI Gap Is Becoming a Chasm | `1a2b19703a885305` | `2026-12-26-ai-gap-becoming-chasm.md` | Not yet mined — strong (spending caps for agents, cheapest model that works) |
| 2026-12-26 | The a16z Show | The Path to AGI Runs Through the Enterprise \| OpenAI's Ronnie Chatterji | `1a2b1dbaf52697e1` | `2026-12-26-agi-through-the-enterprise.md` | Not yet mined — 2+ themes (count the fix-up time, go deep on a few workflows) |
| 2026-12-26 | David Senra | The Future of Software & The Power Of One Person \| DHH & Tobi Lütke | `1a2b3169a1801555` | `2026-12-26-dhh-tobi-power-one-person.md` | Not yet mined — 2+ themes (hand AI the problem not the steps, the owner can build the prototype) |
| 2026-12-26 | The Vergecast | Files are over. All you need are URLs | `1a2b3772a6519c15` | `2026-12-26-files-over-urls.md` | Not yet mined — 2 themes (small throwaway tools, anyone with the link has it) |
| 2026-12-26 | Lenny's Podcast: Product | Google is cooking: Inside DeepMind's non-stop push to win the frontier | `1a2b391885bc1aa1` | `2026-12-26-google-deepmind-frontier-push.md` | Not yet mined — 2 themes (sort complaints into a fix list, turn good taste into a checklist) |
| 2026-12-26 | The a16z Show | From Xbox to Roblox: The New Rules of Consumer AI | `1a2b4978a11f5ce9` | `2026-12-26-xbox-to-roblox-consumer-ai.md` | Not yet mined — 2 themes (ask for customer data only when it helps, judge an assistant by time given back) |

No episode above is exhausted by the 90%-used-twice rule — most haven't been touched at all.
Runway for daily workshops is currently measured in dozens, not days.

**Gmail backlog note (2026-12-15):** The Snipd search `from:hello@snipd.com subject:"Your snips
for"` currently returns about 201 matching threads — far more than the single page of 25 fetched
and archived in this run. This run archived the 25 most recent (2026-11-10 through 2026-12-15,
all previously unarchived). Roughly 176 older threads remain unfetched and unarchived; future
runs should keep paging backward through Gmail search results (using `pageToken`) until the
remaining backlog is archived, per Step 2's instruction to archive every new email regardless of
whether it's today's pick.

**Note (2027-01-01):** this run's branch is stacked on PR #7 (`claude/hopeful-ramanujan-msgims`),
because PR #7 had already archived the Hilary Gridley episode and the Dec 10–15 emails but is not
merged yet. Building on top of it avoided a second copy of those files. Merge PR #7 before this
one. This run archived the 14 Snipd emails dated 2026-12-16 through 2026-12-26 that sit on the
first page of the Gmail search. The Gmail search still estimates about 201 threads, so pages 2 and
later (older than 2026-11-10) are still not archived. PRs #5 and #6 cover part of that older
range.
