# Evaluation: what the experiment showed—and what it didn't

## Problem and hypothesis

I evaluated this experiment for 3 main things: 1, the usefulness of the AI-generated itinerary during planning, 2, how well the plan worked during the trip and 3, how much manual work the process required. The itinerary shared in this repository is the pre-trip planning output. My post-trip observations are based on the routes and attractions I actually used, rather than a complete accuracy audit of the original plan.

## What I compared
I tried two approaches to planning the same Tokyo trip. Both received the same basic information: destination, travel dates, where I was staying (for route planning), family circumstances, and travel preferences.
- **ChatGPT (regular chat)**: I asked ChatGPT to generate a Tokyo itinerary, then researched suggested destinations and routes through follow-up questions in the same conversation. The research was relatively ad hoc and place-by-place. I'd ask about one destination, review the answer, then move on to another destination or route. I was still responsible for coordinating much of the research. I didn't provide ChatGPT with my saved Instagram Reels or test its equivalent agent capabilities.

- **Muse (agent)**: I asked Muse to use my saved Instagram Reels and Threads content, filter for relevant Japan/Tokyo recommendations, and then plan the trip around my requirements. After receiving the broader planning instructions, Muse could coordinate research across days, investigating attractions, transportation, routes, websites, translations, and booking options without requiring me to initiate every individual search. It also had relevant context from previous Muse conversations, which helped personalize some recommendations.

The major difference was access to personal context, particularly my saved Instagram recommendations. This is a comparison of **two separate workflows and their inputs**, not a controlled comparison of model quality. I also **did not test ChatGPT's equivalent agentic features** or hold the prompts, tools, and context constant.

## Evidence from this experiment

| What I evaluated | How I measured it | What happened | Limitations / What it doesn't prove |
|---|---|---|---|
| **Recommendation adoption** | I roughly calculated the percentage of suggested tourist spots from each approach that I actually adopted into my final itinerary. | **~80% of Muse's suggestions vs. ~5% of ChatGPT's suggestions** made it into my final plan. Starting with places I'd already expressed interest in was much more useful than a generic attraction list. | These are approximate, retrospective figures, not formally logged counts. ChatGPT might have produced similarly relevant recommendations with access to the same saved Instagram content. |
| **Planning time** | I compared the total calendar time spent planning this trip with my experience planning similar trips in the past. | **~2 days vs. my usual ~2 weeks.** Muse helped reduce the manual work of collecting recommendations, checking routes, and coordinating research. | Anecdotal comparison, not a controlled time study. I didn't track active working hours, and trip complexity can vary. |
| **Booking savings** | I compared booking options across English- and Chinese-language platforms and applied available promotions. | **Saved approximately US$100** by booking through Chinese-language options instead of the English-language alternatives I had considered. | Actual savings from this trip, but not a systematic comparison of all booking platforms. Promotions, eligibility, and prices change. |
| **Real-world itinerary accuracy** | After the trip, I checked whether I had encountered problems with the routes or opening hours of attractions I actually visited. | **No route or opening-hour problems encountered** during the trip. The planned logistics worked for the activities I used. | This is post-trip feedback. I didn't independently audit every recommendation or visit every suggested attraction. |
| **Ease of using personal context** | I compared the effort required to bring my saved travel recommendations into the planning workflow. | Muse could work with my saved Instagram content without requiring me to manually export the Reels or configure a separate connector. This removed a major setup step. | This reflects the product access and integrations available natively on Muse in my experiment. Third-party scraping tools were available and I didn't test an equivalent ChatGPT workflow with the same content supplied through other means. |

### What didn't work

Before trying Muse, I explored NotebookLM and third-party Instagram scrapers to extract information from my saved Reels.

In my tests, NotebookLM didn't work with the Instagram Reels. The scrapers I explored could extract captions or descriptions but not the actual video content I needed and the Cantonese extraction results I observed were also inconsistent. Regular ChatGPT chat couldn't directly retrieve my saved Reels in the workflow I tried either.

One alternative would have been to build a separate process for extracting videos, transcription, and visual analysis. But that seemed like too much setup effort for what should have been a relatively simple consumer task.

I also didn't test a more equivalent agentic workflow in ChatGPT, so I can't conclude that Muse would outperform it if both had access to the same information and tools.

## Evaluation gaps I would address next time

1. **Recommendation adoption:** The approximate percentage of unique tourist spots suggested by each tool that I kept in my final itinerary. This measures whether a recommendation made it into my plan—not whether I visited it during the trip. I estimated the percentages retrospectively rather than recording exact counts at the time.
2. **Time:** Track active minutes spent prompting, reading, checking, revising, booking, and resolving mistakes—not just the calendar days from start to finish.
3. **Savings:** Keep screenshots of comparable final checkout prices with the same tickets, dates, and conditions, so discounts are independently checkable.
4. **Actual traveler experience:** After the trip, record which planned stops were visited, skipped, or too tiring. I did not treat the generated plan as proof that the trip itself succeeded.
5. **A fairer comparison:** Give both tools the same saved recommendations and compare the output quality separately from the effort required to make that content accessible.

## Product judgment takeaways

The most interesting result was how much the usefulness of the workflow changed when the agent could work with information I'd already accumulated and coordinate research across multiple tools and use cases. With regular ChatGPT chat, I spent more time directing research place by place. With Muse, I spent more time reviewing suggestions, evaluating tradeoffs, and making decisions.

After all, a capability can be technically available, but if getting the right information into the workflow requires substantial user setup, users may never get to experience its value.

Evaluating AI goes beyond whether it produces a good answer. The more important question is whether it reduces the actual manual work required to reach a decision the user can trust.

## Public artifact and privacy note
The [9-day itinerary](9-day-tokyo-itinerary.md) is a sanitized representation of my trip plan, not a current travel guide. I excluded private booking details and personal identifiers. Hours, routes, prices, and promotions can change; anyone reusing the prompt should verify them again before traveling.
