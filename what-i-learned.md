# Evaluation: what the experiment showed—and what it didn't

## Problem and hypothesis

I had accumulated travel recommendations through saved content, but had no efficient way to turn them into a coherent family trip. My working hypothesis was that a consumer agent with access to relevant saved content and research tools could reduce **manual collection and coordination**, while I retained decision-making control.

## Evidence from this experiment

| Dimension | Observation supported by my experiment | What it does **not** establish |
| --- | --- | --- |
| Saved-content organization | I was able to get a Tokyo-relevant recommendation list with relatively little manual iteration | It does not prove extraction was complete or every video was interpreted correctly |
| Personalization | Muse took prior chat context into account, including a previously discussed travel constraint | It does not prove the information came from my social-media behavior; chat history and connected-account content are distinct |
| Tool coordination | The workflow involved destination research, transportation comparisons, websites, and translations | It does not establish which exact backend APIs or browser integrations ran unless verified in agent activity logs |
| Trip feasibility | The itinerary grouped attractions, inserted a recovery day, and rejected long or redundant detours | It does not mean all routing times, prices, accessibility details, or attraction rules were accurate |
| Multilingual research | Researching Japanese-language sources and offers for different travel markets helped surface options | It does not prove that Traditional Chinese searches consistently yield cheaper final bookings |
| Delegation boundary | I chose read-only email access for relevant confirmations, limited name/email-only website reservations, and handled payments myself | Name/email-only bookings can still create commitments; restricting payment access does not remove all risk |
| Perceived efficiency | The workflow felt substantially less manual than assembling saved content and researching each stop myself | No stopwatch study, cost-benefit calculation, or measured time savings were recorded |

## Evaluation gaps I would address next time

1. **Completeness:** Sample a known set of saved Reels and count how many places/products the agent extracts correctly.
2. **Accuracy:** Check a sample of travel times, admission rules, translated claims, and pricing against official sources and record errors.
3. **Efficiency:** Compare hands-on minutes spent collecting, verifying, revising, and booking against a manual workflow; include the review overhead.
4. **Actual traveler experience:** After the trip, record which planned stops were visited, skipped, or too tiring. I did not treat the generated plan as proof that the trip itself succeeded.
5. **Privacy/control:** Review exact tool permissions and keep explicit approval before any action that makes a commitment or shares personal details.

## Product judgment takeaways

- **The starting data mattered:** Deliberately saved recommendations were more useful than an unsolicited generic attractions list.
- **Integration is not the same as intelligence:** Existing content access reduced input friction; prior conversation context helped with personalization; tools helped execute research. These are separate mechanisms.
- **More automation is not always better:** I preferred an agent that could gather and organize information, while reserving purchases and sensitive actions for myself.
- **The standard is usefulness, not an impressive-looking output:** A polished nine-day itinerary still requires factual checks and real-world feedback.

## Scope and disclosure

This is **one personal, non-controlled experiment**. I did not run a like-for-like comparison with ChatGPT's agentic tools, and I have not independently established broader performance claims about Muse. The published itinerary is a sanitized planning artifact; its recommendations are not independently endorsed or guaranteed to remain current.
