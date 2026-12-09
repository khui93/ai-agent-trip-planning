# Evaluation: what the experiment showed—and what it didn't

## Problem and hypothesis

The evaluation is not judged by whether Muse produced a nice-looking itinerary. The real question was whether it helped the user turn saved recommendations into a trip they actually wanted to take, with less work and fewer surprises.

## What I compared
I tried two different planning approaches:
- **ChatGPT (regular chat)**: I asked for a generic Tokyo itinerary, with basic personal preference, without supplying my saved Instagram recommendations or the detailed personalized context. In the same chat asked ChatGPT to research and review each destination. Context from a single thread only.  
- **Muse**: I asked it to plan around my saved travel content, context from our previous conversations, and family constraints, while using tools to investigate routes, websites, and booking options.

This is a comparison of **two separate workflows and their inputs**, not a controlled comparison of model quality. I did not test ChatGPT's equivalent agentic features or hold the prompts, tools, and context constant.

## Evidence from this experiment

| What I looked at | My result | How I would interpret it |
| --- | --- | --- |
| **How many suggested sightseeing spots made the final itinerary?** | Roughly **80%** of the Muse suggestions versus **5%** of the generic ChatGPT suggestions. | I estimated this by looking at the share of suggested tourist spots that I kept in the final itinerary. The counts weren't formally logged, and the inputs were different. This mainly tells me that starting from my own saved interests was much more relevant than a generic list. |
| **Planning time** | I finished the planning in about **2 days**, compared with the **2 weeks** I would typically spend planning a similar trip. | The two-week figure is based on my previous experience, not a stopwatch or a controlled baseline. I also didn't separately track active work time versus time waiting for research or decisions. |
| **Booking discounts** | I saved approximately **US$100** by finding and using offers through Chinese-language booking options rather than the English-language options I had considered. | This is my approximate booking saving for this trip, not proof that Chinese-language sites are always cheaper. Prices, eligibility, timing, and promotions can vary. |
| **Routes and opening hours after the trip** | I encountered **no problems** with the planned routes or attraction opening hours during the trip. | That's effectively **100% of the route and opening-hour checks I encountered without an observed issue**, but I didn't audit every planned stop or record a complete denominator. It is not a validated 100% accuracy rate for every AI claim. |

## What worked particularly well
**Starting with my saved content.** This was the clearest improvement. I already knew what interested me; I needed help finding, organizing, and fitting those ideas into a realistic plan. The rough 80% versus 5% retention comparison reflects that difference in relevance—not necessarily a difference in raw model intelligence.

**Letting the agent coordinate the research.** Muse helped me investigate routes, commute patterns, places to eat near attractions, Japanese-language sites, and booking options. The commute research is sophisticated enough to plan the commute from hotel to spot A-B-C and back to the hotel, instead of simple point-to-point evaluation. I could also spend more time choosing and reviewing rather than switching between tabs. It also remembered that I was pregnant from previous chats, which saved me from re-explaining that constraint. My saved Meta content, prior chat context, and agent tool use were three different contributors to the experience.

## Evaluation gaps I would address next time

1. **Recommendation adoption:** Save the complete original suggestion lists, record the number of unique suggested places in each, and mark each as kept, rejected, or visited. Compare similar recommendation sets and distinguish kept in the plan from actually visited.
2. **Time:** Track active minutes spent prompting, reading, checking, revising, booking, and resolving mistakes—not just the calendar days from start to finish.
3. **Savings:** Keep screenshots of comparable final checkout prices with the same tickets, dates, and conditions, so discounts are independently checkable.
4. **Actual traveler experience:** After the trip, record which planned stops were visited, skipped, or too tiring. I did not treat the generated plan as proof that the trip itself succeeded.
5. **Privacy/control:** Keep using read-only email for confirmations, name/email-only reservations when appropriate, and human control over payments. A reservation without payment details may still carry cancellation or no-show obligations.

## Product judgment takeaways

- **The starting data mattered:** Deliberately saved recommendations were more useful than an unsolicited generic attractions list.
- **Integration is not the same as intelligence:** Existing content access reduced input friction; prior conversation context helped with personalization; tools helped execute research. These are separate mechanisms.
- **More automation is not always better:** I preferred an agent that could gather and organize information, while reserving purchases and sensitive actions for myself.
- **The standard is usefulness, not an impressive-looking output:** A polished nine-day itinerary still requires factual checks and real-world feedback.

## Public artifact and privacy note
The [9-day itinerary](../outputs/9-day-tokyo-itinerary.md) is a sanitized representation of my trip plan, not a current travel guide. I excluded private booking details and personal identifiers. Hours, routes, prices, and promotions can change; anyone reusing the prompt should verify them again before traveling.
