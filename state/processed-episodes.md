# Processed episodes

One row per **workshop** built — not per episode. A single episode now yields several workshops
(one per concrete concept), so the same Gmail message ID appears more than once as its episode
gets mined for different concepts on different days. `Concept` names which one each row covers.

The routine reads this and the `Used in` field on every snip in `sources/snips/` before picking
a concept. A snip's `Used in` field is a list — a snip can be cited in more than one workshop.
An episode is exhausted (no longer a source for new workshops) only once at least 90% of its
snips have each been cited in two or more workshops. See `CLAUDE.md` Step 1 and Step 3.

Append-only. Newest at the bottom.

**2026-12-01 note for the next merge:** this run discovered that an older, still-unmerged branch
(`claude/hopeful-ramanujan-hvnwl8`, PR #5, "The 60-20-20 Build," already posted to Slack as
"Workshop 08" on 2026-11-15) had independently archived the same 16 backlog Snipd episodes this
run also archived (under different filenames) and had already built a workshop from the Tulsee
Doshi episode (`1a1d690844e605f3`). Each scheduled run branches fresh off `main`, so an unmerged
PR's archive/ledger state isn't visible to the next run — this caused real duplicate work. This
run checked open PRs and Slack before building and picked a different, still-unused episode
instead. **Whoever merges PR #5 and this branch should dedupe the two sets of
`sources/snips/` files for the same 16 episodes (same content, different filenames) before
either lands on `main`.**

| Built | Show | Episode | Gmail message ID | Concept | Snips cited | Workshop |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-09-30 | Lenny's Podcast: Product | Why companies are becoming a series of loops \| Anish Acharya (a16z) | `1a0ca56e2e758bc1` | (pre-dates per-concept tracking) | 7 of 14 | `workshops/2026-09-30-the-loop-audit` |
| 2026-09-30 | Lenny's Podcast: Product | How we built Grok Bot in a month \| Roman Ugarte (SpaceXAI) | `1a0ca2d95582bf0b` | (pre-dates per-concept tracking) | 10 of 17 | `workshops/2026-09-30-the-colleague-audit` |
| 2026-10-01 | Super Data Science: ML & AI | 1024: In Case You Missed It in August 2026 | `1a0a0b550e180e54` | (pre-dates per-concept tracking) | 10 of 11 | `workshops/2026-10-01-the-proof-audit` |
| 2026-10-13 | Lenny's Podcast: Product | OpenAI's Head of ChatGPT: We're entering a new era of AI (again) \| Tibo Sottiaux | `1a10ca55f2a41555` | Standing Watch | 3 of 10 | `workshops/2026-10-13-the-standing-watch` |
| 2026-10-15 | How I AI | Jev: 8 real use cases for the fastest, cheapest model I've ever used \| John Lindquist | `1a13a4c9edf357fa` | The Sorting Line | 5 of 11 | `workshops/2026-10-15-the-sorting-line` |
| 2026-12-01 | How I AI | How OpenAI uses ChatGPT Sites (live at DevDay!) \| Kath Korevec (Product Lead) | `1a1428de2b7cb842` | AI Can Draft It. A Person Still Hits Send. | 1 of 11 | `workshops/2026-12-01-ai-can-draft-it-a-person-still-hits-send` |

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
| 2026-10-16 | How I AI | How OpenAI uses ChatGPT Sites (live at DevDay!) \| Kath Korevec (Product Lead) | `1a1428de2b7cb842` | `2026-10-16-openai-chatgpt-sites.md` | 1 workshop built (AI Can Draft It. A Person Still Hits Send.); 10 of 11 snips still at zero citations — 6 more themes identified for later (quiet monitoring, personalized views, describe-your-data auto-connectors, scheduled personal automations, user-extensible skills, fast iteration) |
| 2026-10-20 | The Daily | Elizabeth Holmes and Nathan Fielder Keep Us Guessing | `1a15810d597376b5` | `2026-10-20-elizabeth-holmes-nathan-fielder.md` | Not yet mined — pure film/culture commentary, no business-owner angle, all themes low-actionability |
| 2026-10-22 | Lenny's Podcast: Product | Why every company now needs to think and operate like a lab \| Josh Woodward (Google Labs, Gemini, AI Studio) | `1a1625cc1be7c21a` | `2026-10-22-operate-like-a-lab-team.md` | Not yet mined — 9 themes identified, 16 snips |
| 2026-10-23 | Lenny's Podcast: Product | Inside the black box of AI: How AI models actually think \| Emmanuel Ameisen (Anthropic) | `1a16904879fcb5f0` | `2026-10-23-inside-black-box-ai.md` | Not yet mined — 8 themes identified, 23 snips |
| 2026-10-23 | The a16z Show | The Frontier Ideas a16z Wants to Fund \| Marc Andreessen, Ben Horowitz & Chris Dixon | `1a1683666515d96a` | `2026-10-23-a16z-frontier-ideas.md` | Not yet mined — mostly VC/macro framing; a couple of business-relevant themes (build beyond existing categories, agents as economic participants) |
| 2026-10-23 | The a16z Show | Why Real-World AI Is Harder Than the Benchmark \| EliseAI's Mario Martone | `1a168ce22c8627d8` | `2026-10-23-real-world-ai-harder-benchmark.md` | Not yet mined — 6 themes identified, 8 snips |
| 2026-10-23 | Lenny's Podcast: Product | Head of Claude Code: What happens after coding is solved \| Boris Cherny | `1a168b2f597ba22e` | `2026-10-23-claude-code-coding-is-solved.md` | Not yet mined — 9 themes identified, 17 snips |
| 2026-11-07 | Lenny's Podcast: Product | OpenAI Codex lead on the new shape of product work \| Andrew Ambrosino | `1a1b6dad727df88e` | `2026-11-07-codex-product-work.md` | Not yet mined — 15 themes identified, 17 snips; strong AI/business-automation material |
| 2026-11-07 | Hard Fork | Why the Tech Right Lost Big This Week | `1a1b583dbbcf1df6` | `2026-11-07-tech-right-lost-big-week.md` | Not yet mined — 5 themes identified, 12 snips |
| 2026-11-07 | The a16z Show | Garry Tan on Taste, Agents and Founder Ambition | `1a1b6ce2d8dec71d` | `2026-11-07-garry-tan-taste-agents-ambition.md` | Not yet mined — unusually large email, 104 verified-distinct snips; deep runway for future workshops |
| 2026-11-07 | Latent Space: The AI Engineer Podcast | Lab-in-the-Loop at Compute Speed — Ian Quigley, Leash Bio | `1a1b6c18dc2be7d6` | `2026-11-07-lab-in-the-loop-compute-speed.md` | Not yet mined — 14 snips, specialized biotech-lab-ops domain; check for a transferable small-business angle |
| 2026-11-07 | The a16z Show | The Race to Recursive Self-Improving AI | `1a1b6b2d8b837aa8` | `2026-11-07-race-to-recursive-self-improving-ai.md` | Not yet mined — 12 snips |
| 2026-11-07 | Lenny's Podcast: Product | AI's third era: the rise of persistent AI coworkers \| Tara Seshan (Product Lead, ChatGPT Work) | `1a1b5ad1639adad6` | `2026-11-07-ais-third-era-persistent-coworkers.md` | Not yet mined — 11 snips |
| 2026-11-09 | The a16z Show | The Health Interventions Actually Worth Your Time \| Justin Mares | `1a1bdc68b99c4286` | `2026-11-09-health-interventions-worth-time.md` | Not yet mined — only 2 snips in this email, both personal-health content, low business-owner actionability |
| 2026-11-10 | Stuff You Missed in History Class | Anne of Brittany | `1a1c5125a6117812` | `2026-11-10-anne-of-brittany.md` | Not yet mined — pure history content, no business-owner angle, all themes low-actionability |
| 2026-11-10 | The a16z Show | Inside Salesforce's $100 Billion M&A Playbook \| John Somorjai | `1a1c47cdc34bb565` | `2026-11-10-salesforce-ma-playbook.md` | Not yet mined — 9 themes identified, 9 snips |
| 2026-11-13 | Lenny's Podcast: Product | Why PMs are suddenly valuable again \| Tulsee Doshi (Head of Product, Gemini) | `1a1d690844e605f3` | `2026-11-13-pms-suddenly-valuable-again.md` | Not yet mined on this branch — 7+ themes identified (judge the surprises not just the spec, safety as ongoing monitoring, the model's own UX, taste as scarce skill, build your own small eval before trusting a tool, the 60-20-20 scoping rule, make space to build the skill, one pilot task builds the habit, split data-gathering from judgment). **Note:** a separate, not-yet-merged branch/PR (`claude/hopeful-ramanujan-hvnwl8`, PR #5, "The 60-20-20 Build") already built and Slack-posted a workshop from this episode on 2026-11-15 — confirm that PR's status before building a second workshop here. |

No episode above is exhausted by the 90%-used-twice rule — most haven't been touched at all.
Runway for daily workshops is currently measured in dozens, not days.
