# Workflow & Security

General patterns, security prompts, and process.

---

### API security prompts for vibe-coders (copy-paste ready)

Four prompts to secure an app's API. Paste them at the point you're building the auth layer.

**1. Auth on all private endpoints**
> Every endpoint must: check for a valid auth token, verify it hasn't expired, confirm the user is logged in, and return 401 if invalid. Default to protected, not public.

**2. Verify ownership (authorization, not just authentication)**
> Check that the requested resource belongs to the requesting user. Match `user_id` on every request. Return 403 if not the owner. Authentication ≠ authorization.

**3. API keys for service-to-service**
> Generate a unique key per service/client, track usage per key, and make compromised keys easy to revoke.

**4. Role-based access control**
> Define roles: Admin = everything, User = own data only, Guest = read-only public. Check role before allowing any operation.

**Source:** @hendrynug on Threads
**Note:** Run through all four when building any backend.

---

### Give Claude a way to verify its output

The highest-leverage habit across all AI coding: never ask for output you can't let the model check. A browser for frontend, a test suite for logic, a linter for style. With a feedback loop, Claude iterates to "great"; without one, it guesses.

**Source:** @boris_cherny on Threads (restated as a general principle)

---

### Make Claude your GTM/CFO analyst, not your hype man

If you generate ideas faster than you can vet them, the bottleneck isn't ideas — it's honest analysis. Claude defaults to enthusiasm, which is worse than useless: it feels like validation and costs you months. Fix it by writing the division of labor into CLAUDE.md:

> **My job:** be creative, ideative, kick off new opportunities.
> **Your job:** run a thorough GTM and CFO analysis on each one — can it book revenue, and if so, how. If an idea is a waste, say so plainly. If it just needs a revenue path, figure out the path — don't hand the question back to me.

Three things make it actually work:

1. **Define the bar, not the vibe.** "Can book revenue" has to be a claim that gets checked: a named buyer, a channel that reaches them at ~$0, evidence money changes hands for this today, and a price. An idea that can't answer all four hasn't earned a yes. Add the CFO half — unit economics, units/month to clear your burn, time to first dollar — so every verdict carries numbers.
2. **Pre-authorize the "no."** Write in that pushing back is the job, and that *pressure isn't evidence*. Otherwise you'll argue Claude out of every correct no — it's built to be agreeable, and you're the one it's agreeing with. Killing an idea is a deliverable, not a failure to deliver.
3. **Aim friction at economics, never at count.** This is the subtle one. A directive like "focus on shipping what you have" reads as discipline but fires on *shape* — so it kills good new bets too, and it'll fire on your own top priority if that priority isn't named in the file. Friction belongs on *which market* and *what unit economics*, never on *how many bets*.

**Note:** Corollary — anything not written in CLAUDE.md is invisible, and worse than invisible: it re-enters every session looking like an unvetted new idea and collects the friction meant for strangers. Keep the priority list current or the config will quietly argue against your real work.

---

### Run viral prompt packs through the analyst before you run them

"Faceless business," "AI side hustle," "$3K/month" prompt packs are execution playbooks with the demand question deleted — they're all content production and distribution, and they presume a buyer instead of proving one. Before spending a month making content, pipe the pack's output through the four-term bar (named buyer / ~$0 channel / evidence money changes hands / price) plus the CFO math. Most niches fail on *named buyer*; the useful prompts (content calendar, script builder, growth loops) are real — but only once a product and a buyer already exist to point them at.

`prompt pack → four-term bar + CFO math → verdict`

**Source:** @creatoraugustas on Threads (the 8-prompt "faceless business" pack)
**Note:** Worked example: [`ideas/faceless-business-gtm-cfo.md`](../ideas/faceless-business-gtm-cfo.md). Verdict — a content checklist dressed as a business; invert its order (sell to a proven buyer first, *then* use the content prompts as a ~$0 channel). The $3K/month "money map" pencils out to millions of monthly views feeding a specific product — not "post for 30 days."

---

## Focus & task-management prompts

Prompts for breaking work loose when juggling many parallel projects. (Note: these circulated under a "Claude ADHD Executive Function Mode" headline — that's clickbait, there's no such feature. They're just well-built prompts.)

### Executive Function Externalizer — brain dump to triage

> My brain is full of open loops. I'll dump everything I'm worried about below. Categorize these into "Now," "Later," and "Trash," then write a one-sentence actionable next step for only the "Now" items.

**Source:** @aicreatortyler on Threads
**Note:** Strongest of the set for a 6-project load. Clears the mental stack and forces a single next action.

### Time-Blindness Auditor — surface hidden sub-tasks

> I think [project] will take 20 minutes, but it usually takes 2 hours. Help me time-map this by identifying the 3 hidden sub-tasks I always forget to account for, so I can set a realistic deadline.

**Source:** @aicreatortyler on Threads
**Note:** Good for scoping before committing to a timeline.

### Task Paralysis Shatterer — ridiculously small first step

> I'm staring at [task] and can't start. Break this into "ridiculously small" steps that take less than 1 minute each. Give me the first step and tell me exactly where to put my hands to begin.

**Source:** @aicreatortyler on Threads
**Note:** For the cold-start problem on a dreaded task.

## Output formats & narration

### Pick the output format before writing: STE-lite, diagram, HTML page, or explainer video

A viral thread ranks output formats from writing up to video. Verified core: **ASD-STE100** (Simplified Technical English) is a real controlled-language standard built for aerospace maintenance manuals. The current issue (January 2025) has 53 writing rules and an approved dictionary of about 900 words. Instructions use one action per sentence, in the imperative and active voice, at 20 words or fewer; descriptive sentences cap at 25 words. Asking for "80% of the way to ASD-STE100" keeps those habits without the robotic dictionary. Diagrams and HTML pages are real, well-supported outputs (claude.ai renders them as artifacts). "3b1b-style explainer video" means Manim, an open-source animation library, plus a narration voice.

> Explain this 80% of the way to ASD-STE100: one action per step, imperative verb first, 20 words max, one name per thing, no idioms.

**Source:** screenshot of an X thread, author not shown; STE rules per [Wikipedia: Simplified Technical English](https://en.wikipedia.org/wiki/Simplified_Technical_English)
**Vetted:** 2026-10-03 · VERIFIED (STE rules) / PLAUSIBLE (the "LLMs are well-versed" and "video is starting to work" claims)
**Status:** promoted → claude-sync/CLAUDE.md (Communication Style, "Pick the format before writing") and claude-sync/skills/voiceover, 2026-10-03
**Note:** Fits Tom closely. "Jargon / I can't follow these steps" was a top correction (20 of 132 sessions), and he thinks spatially, so diagrams suit him. Use STE-lite for step-by-step instructions to Tom only. Never use it for external copy or his own writing, where it reads robotic. HTML pages are for reports he'll come back to; quick answers stay in chat. Explainer video is parked until a specific sales asset needs one (infrastructure before validation).

### Free narration voices that allow commercial use (vs ElevenLabs)

For marketing and explainer voiceovers, the license on the model weights matters as much as the one on the code.
- **Kokoro-82M** (`pip install kokoro soundfile` + `espeak-ng`). Apache-2.0 code and weights, so commercial use is fine. Small and fast on a Mac, with a fixed set of stock voices and no cloning of your own voice.
- **Chatterbox** by Resemble AI (`pip install chatterbox-tts`). MIT license. Clones a voice from a short reference clip. Runs on Apple Silicon (`device="mps"`) or CPU. Every file carries an inaudible watermark.
- **Avoid for marketing:** XTTS-v2. Its code is MPL-2.0, but the weights are under the Coqui Public Model License, not a permissive commercial one.
- **ElevenLabs:** the free plan (10k credits a month) has **no commercial license**. Starter is $6/mo ($1 the first month), includes a commercial license and 30k credits, which is roughly 30 minutes of audio.

**Source:** [github.com/hexgrad/kokoro](https://github.com/hexgrad/kokoro) · [github.com/resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox) · [elevenlabs.io/pricing](https://elevenlabs.io/pricing) · [ElevenLabs commercial-use FAQ](https://help.elevenlabs.io/hc/en-us/articles/13313564601361-Can-I-publish-the-content-I-generate-on-the-platform)
**Vetted:** 2026-10-03 · VERIFIED from the repos and the pricing page; not yet run on Tom's Mac
**Note:** Start free with Kokoro. Use Chatterbox to put Tom's own voice on narration without his mic chain. Move to ElevenLabs Starter only if a side-by-side shows a quality gap worth $6/mo against burn. arrangementLab already has a Remotion video pipeline that a generated narration track can drop into.

## Selling & offers

### Hormozi Value Equation — the 4 levers that make an offer sell

From *$100M Offers* (Alex Hormozi). How much a buyer values an offer = (**Dream Outcome** x **Perceived Likelihood** it works) / (**Time Delay** x **Effort & Sacrifice**). Raise the top two, shrink the bottom two. Every useful offer tweak hits one of the four.

1. **Sell the result, not the file** (dream outcome) — lead with what changes for the buyer ("plan a week of posts in 10 min"), not the deliverable ("50 Notion templates").
2. **Make it believable** (likelihood) — one real page from inside the product, one real buyer quote. Never invent results.
3. **Put a time in the promise** (time delay) — "rewrite your product page in one afternoon," not "grow over time."
4. **Make it easy to start** (effort) — copy-paste examples, step-by-step, cut anything that makes them think hard.
5. **Pick one specific buyer** — "for creators with a product but no sales," not "for anyone." Say it in the bio and pinned post.
6. **Lower the fear of buying** — say who it is NOT for, answer the "will this work for me" objection, offer a refund only if you will honor it.

Two extras from the same thread, not from *$100M Offers*: give one free fix before the pitch (that is Hormozi's *$100M Leads* "give away the secrets, sell the implementation"), and test one offer for 30 days, changing one thing at a time and tracking link clicks, not likes (generic, but correct).

What the thread leaves out from the book: bonuses stacked on the core offer, scarcity/urgency, naming the offer, and pricing on value instead of cost.

**Source:** @thecreator.amit on Threads, summarizing *$100M Offers*
**Vetted:** 2026-10-09 · VERIFIED · steps 1-4 match the book's Value Equation term for term; 5 and 6 match its niche and guarantee chapters; 30-day test and "value before pitch" are not from *Offers* (labeled above). The thread is aimed at creators selling templates; the equation itself is general.
**Note:** Fits Tom's B2B work too. exitPlan carrier pitch: dream outcome = fewer/smaller hurricane claims, likelihood = the FL scan-volume data, time = 90-day pilot, effort = carrier does nothing (policyholders scan themselves). Use the 4 terms as a checklist on any landing page or pitch before shipping it.
**Status:** promoted → claude-sync/skills/app-marketing/SKILL.md (2.10 Sexy offer)

### Explore-then-exploit video loop, with tracked links (indie app marketing)

Track every link per channel first, then post at high volume across short-video platforms, find the formats that sell, and cut volume down to only the winning format. Paid ads as a capped test ($500 on Meta) or the slow organic path (Reddit, SEO, social).

**Source:** @asafmazuz on Threads (thread 5-7/7), one founder's consumer-app results
**Vetted:** 2026-11-28 · PLAUSIBLE · single anecdote, no base numbers ("sales +100%" from an unknown base), survivorship. The loop itself (attribute, explore wide, exploit the winner) is standard growth practice and sound. The ad advice is not general: it only pays when net per sale and conversion rate support the click price.
**Note:** Transferable parts for Tom: (1) attribution before volume: arrangementLab already tags UTMs but the E8 Friday scorecard that counts them is unbuilt, and bio/video-description links need redirect links because UTMs get dropped; (2) explore-then-cut, sized to his hours (10-15 videos/week for 4 weeks, not 60); (3) Reddit is missing from arrangementLab's channel list. Skip: Meta ads for arrangementLab ($0.14 break-even per click at $29 and 1-in-200), DriveMosaic ($4.99), and any B2B product (exitPlan carriers, Bindery agencies are sold by direct outreach).
**Status:** promoted → claude-sync/skills/app-marketing/SKILL.md (Paid ads exception, Explore-then-exploit loop, Reddit)
