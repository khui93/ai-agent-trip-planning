# Planning a 9-day Tokyo family trip with an AI agent

**A no-code consumer AI experiment** | Travel planning, personal context, tool orchestration, and bounded autonomy

## What I wanted to solve

I already had travel ideas saved across Instagram and other Meta apps. My problem was turning those fragmented recommendations into a usable trip plan for a multigenerational group—not generating another generic Tokyo itinerary.

I experimented with **Muse** as an AI agent to help organize saved recommendations, research logistics and multilingual sources, and develop a family-friendly plan. This repository documents the instructions, a **privacy-edited version of an actual nine-day planning output**, and what I could and couldn't evaluate.

**This is a case study, not an app. There is no application code.**

## Read the artifacts

| Artifact | Purpose |
| --- | --- |
| [Reusable trip-planning prompt](prompts/trip-planning-prompt.md) | Adapted from the prompt I used; includes explicit permission and privacy boundaries |
| [Nine-day Tokyo plan](outputs/9-day-tokyo-itinerary.md) | Sanitized summary of the produced itinerary, including optional stops and tradeoffs |
| [Evaluation and limitations](evaluation/what-i-learned.md) | Evidence, observed benefits, human review, and what was not measured |

## Workflow

1. **Collect:** Ask the agent to review the travel content I deliberately saved, where access is supported and authorized.
2. **Curate:** Keep relevant Tokyo-area recommendations; categorize detours and weak-fit suggestions as optional or skip.
3. **Constrain:** Plan around the group's mobility, age mix, rest needs, and already-booked logistics.
4. **Research:** Investigate places, routes, public websites, Japanese-language information, and offers across different travel markets.
5. **Decide:** Review uncertain facts and tradeoffs myself. The agent can assist with limited low-information reservations, but not purchases or payments.

## What made this interesting

- Saved content was a better starting point than an AI-generated generic attraction list.
- The agent could coordinate multiple research tasks, including transport and multilingual research.
- Existing Meta-platform saved content reduced manual collection work. Separately, context from **prior conversations** informed personalization; that should not be mistaken for inferred access to every Meta account activity.
- I chose **limited autonomy**: read-only access to relevant email confirmations when explicitly granted, no email sending, and no sharing of bank or payment details. For reservations requiring more sensitive details or payment, I completed them myself.

## Evaluation in one paragraph

I observed less manual collection and research effort, an itinerary organized around one primary activity per day, and explicit keep/optional/skip decisions. I did **not** record time-on-task, run a controlled tool comparison, independently audit every price/route/opening hour, or measure how the trip actually went. The itinerary therefore demonstrates **planning output**, not proven travel outcomes. See [evaluation](evaluation/what-i-learned.md).

## Privacy and publication choices

This public version intentionally removes the exact hotel, hotel street address, flight numbers, flight times, travel dates, booking confirmation statuses, names, email addresses, and other identifying booking data. The attached private HTML source and its embedded imagery are **not** included. Relative day labels and public attraction names remain to show the actual planning logic.

The text is a documented example, **not a current travel guide**. Prices, schedules, admission rules, transport options, accessibility, and booking policies may change and require official-source verification.

## Full personal narrative

The companion Substack article covers why I tried this workflow and how it felt to use it. **Add the published Substack URL here once available.**

## Reuse

You can adapt the prompt for your own trip, but only grant access to accounts and actions you are comfortable authorizing. A copied prompt does not grant integrations or permissions by itself. Do not upload private reservations or other personal data into a public repository.
