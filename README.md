# Planning a 9-day Tokyo family trip with an AI agent

**A no-code consumer AI experiment** | Travel planning, personal context, tool orchestration, and bounded autonomy

## What I wanted to solve

I already had travel ideas saved across Instagram and other Meta apps. My problem was turning those fragmented recommendations into a usable trip plan for a multigenerational group instead of generating another generic Tokyo itinerary.

I experimented with **Muse** as an AI agent to help organize saved recommendations, research logistics and multilingual sources, and develop a family-friendly plan. This repository documents the instructions, a **privacy-edited version of an actual nine-day planning output**, and what I could and couldn't evaluate.

**This is a case study using existing AI tool, not an app. There is no application code.**

## Read the artifacts

| Artifact | Purpose |
| --- | --- |
| [Reusable trip-planning prompt](prompts/trip-planning-prompt.md) | Adapted from the prompt I used; includes explicit permission and privacy boundaries |
| [Nine-day Tokyo plan](outputs/9-day-tokyo-itinerary.md) | Sanitized summary of the produced itinerary, including optional stops and tradeoffs |
| [Evaluation and limitations](evaluation/what-i-learned.md) | Evidence, observed benefits, human review, and what was not measured |

## Agent Workflow

1. **Collect:** Ask the agent to review the travel content I deliberately saved, where access is supported and authorized. 
2. **Curate:** Exclude content that is irrelevant to Tokyo-area; categorize content into tourist spot, hotel and shopping recommendations, evaluate detours and weak-fit suggestions as optional or skip.
3. **Constrain:** Plan around the group's mobility, age mix, rest needs, and already-booked logistics.
4. **Research:** Investigate places, routes, public websites, Japanese-language information and offers across different travel markets.
5. **Decide:** Review uncertain facts and tradeoffs with human evaluation. The agent can assist with limited low-information reservations, but not purchases or payments.

## What made this interesting

- Saved content was a better starting point than an AI-generated generic attraction list. (80% vs 5% adopted itinerary)
- The agent could coordinate multiple research tasks, including transport and multilingual information research.
- Existing Meta-platform saved content reduced manual collection work. Separately, context from **prior conversations** informed personalization; that should not be mistaken for inferred access to every Meta account activity.
- I chose **limited autonomy**: read-only access to relevant email confirmations when explicitly granted, no email sending, and no sharing of bank or payment details. For reservations, only allowed form-based request, for those requiring more sensitive details or payment, human (me) is involved.

## Evaluation in one paragraph

The biggest take away was how much the **starting information** mattered. As a rough check, I counted which suggested sightseeing spots made it into my final itinerary: I kept approximately **80% of Muse's suggestions** when it worked from my saved recommendations and personal context, compared with around **5% from a generic itinerary I requested in regular ChatGPT chat.** Though this wasn't an apples-to-apples model test as the prompts and available context were different.

I finished planning in roughly **two days, versus the two weeks** I would typically spend on a trip like this (based on memory from panning past trips). 

Comparing booking options in Traditional Chinese and English also helped me save about US$100 in discounts.

And during the trip, I didn't encounter problems with the planned routes or attraction opening hours, which is a positive proof of the agent's research skills.

## Privacy and publication choices

This public version share in this GitHub intentionally removes the exact travel detail, such as hotel, flight numbers, flight times, travel dates and other identifying booking data. The attached private HTML source and its embedded imagery are **not** included. Relative day labels and public attraction names remain to show the actual planning logic.

The text is a documented example, **not a current travel guide**. Prices, schedules, admission rules, transport options, accessibility, and booking policies may change and require official-source verification.

## Full personal narrative

This companion [Substack article](https://mypmjournal.substack.com/p/i-used-muse-to-plan-my-tokyo-trip?r=931ejo&utm_campaign=post&utm_medium=web&showWelcomeOnShare=true) covers more details about why I tried this workflow and how it felt to use it. 

## Reuse

You can adapt the prompt for your own trip, but only grant access to accounts and actions you are comfortable authorizing. A copied prompt does not grant integrations or permissions by itself. 
