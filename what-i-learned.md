# Evaluation: what the experiment showed—and what it didn't

## Problem and hypothesis

I evaluated this experiment in two stages: 1, how useful the AI-generated itinerary was during planning, and 2, how well the plan worked when I actually traveled. The itinerary shared in this repository is the pre-trip planning output. My post-trip observations are based on the routes and attractions I actually used, not every suggestion in the original plan.

## What I compared
I tried two approaches to planning the same Tokyo trip. Both received the same basic information: destination, travel dates, where I was staying (for route planning), family circumstances, and travel preferences.
- **ChatGPT (regular chat)**: I asked ChatGPT to generate a Tokyo itinerary and research the suggested destinations within the same conversation. I didn't provide my saved Instagram Reels or a detailed list of the places I'd already collected.
- **Muse**: I asked Muse to plan around my saved Instagram travel recommendations, along with the same trip requirements. Muse also had relevant context from our previous conversations and could coordinate additional research tasks.

The major difference was access to personal context, particularly my saved Instagram recommendations. This is a comparison of **two separate workflows and their inputs**, not a controlled comparison of model quality. I did not test ChatGPT's equivalent agentic features or hold the prompts, tools, and context constant.

## Evidence from this experiment

| What I evaluated | How I measured it | What happened | Limitations / What it doesn't prove |
|---|---|---|---|
| **Recommendation adoption** | I roughly calculated the percentage of suggested tourist spots from each approach that I actually adopted into my final itinerary. | **~80% of Muse's suggestions vs. ~5% of ChatGPT's suggestions** made it into my final plan. Starting with places I'd already expressed interest in was much more useful than a generic attraction list. | These are approximate, retrospective figures, not formally logged counts. ChatGPT might have produced similarly relevant recommendations with access to the same saved Instagram content. |
| **Planning time** | I compared the total calendar time spent planning this trip with my experience planning similar trips in the past. | **~2 days vs. my usual ~2 weeks.** Muse helped reduce the manual work of collecting recommendations, checking routes, and coordinating research. | Anecdotal comparison, not a controlled time study. I didn't track active working hours, and trip complexity can vary. |
| **Booking savings** | I compared booking options across English- and Chinese-language platforms and applied available promotions. | **Saved approximately US$100** by booking through Chinese-language options instead of the English-language alternatives I had considered. | Actual savings from this trip, but not a systematic comparison of all booking platforms. Promotions, eligibility, and prices change. |
| **Real-world itinerary accuracy** | After the trip, I checked whether I had encountered problems with the routes or opening hours of attractions I actually visited. | **No route or opening-hour problems encountered** during the trip. The planned logistics worked for the activities I used. | This is post-trip feedback. I didn't independently audit every recommendation or visit every suggested attraction. |
| **Ease of using personal context** | I compared the effort required to bring my saved travel recommendations into the planning workflow. | Muse could work with my saved Instagram content without requiring me to manually export the Reels or configure a separate connector. This removed a major setup step. | This reflects the product access and integrations available natively on Muse in my experiment. Third-party scrapping tools available and I didn't test an equivalent ChatGPT workflow with the same content supplied through other means. |

### What mattered most

The biggest takeaway for me wasn't that one AI model was smarter than another. **It was how much the starting context and ease of access to that context affected the usefulness of the output.**

Both tools had my basic travel requirements. But Muse could work with recommendations I'd already saved through my everyday habits, without asking me to manually collect and reorganize everything first.

In theory, ChatGPT might have delivered a similar result with the same information. But getting that information into the workflow was exactly the problem I was trying to solve.

**For this experiment, the advantage wasn't just what the AI could do. It was how little work I had to do before the AI could become useful when the platform has all data in the ecosystem conntected in one place.**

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
The [9-day itinerary](9-day-tokyo-itinerary.md) is a sanitized representation of my trip plan, not a current travel guide. I excluded private booking details and personal identifiers. Hours, routes, prices, and promotions can change; anyone reusing the prompt should verify them again before traveling.
