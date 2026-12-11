# Planning a 9-day Tokyo family trip with an AI agent

**A no-code experiment with Muse AI** | turning saved Instagram travel recommendations into a practical 9-day Tokyo itinerary.

[Try my trip-planning prompt](trip-planning-prompt.md) : The reusable prompt I used, edited to remove personal information.

[See my 9-day Tokyo itinerary](9-day-tokyo-itinerary.md) : My actual itinerary, with sensitive booking and personal details removed.

[What I learned / Evaluation](what-i-learned.md) : My results, observations, and lessons from the experiment.


## What I wanted to solve

I had saved countless Instagram Reels and Threads posts about restaurants, attractions, and shopping in Japan. Saving them was easy. Going back through everything and turning those scattered recommendations into a real itinerary? Not so much.

I was planning a Tokyo trip with my multigenerational family. I wasn't looking for another generic list of tourist attractions. I wanted to visit places I'd already found interesting, while balancing family comfort, travel time, and everyone's different needs.

I initially explored NotebookLM and third-party Instagram scrapers to organize my saved content. In my tests, NotebookLM didn't work with the Instagram Reels I needed, while the scrapers I tried could retrieve captions or descriptions but not the actual video content I wanted. Regular ChatGPT chat couldn't directly retrieve my saved Reels either.

Building a separate workflow for video extraction, transcription, and analysis seemed like too much effort for what should be a fairly simple consumer problem.

So I decided to try Muse.

**This repository documents my workflow, the reusable prompt, a privacy-edited version of my actual nine-day itinerary, and what I learned after the trip.** This isn't an app, and there's no application code.

## The workflow I used

I didn't organize hundreds of saved posts into new folders or prepare a separate document explaining my interests. I simply asked Muse to go through the saved Instagram Reels and Threads content it could access and extract recommendations relevant to Japan, particularly Tokyo.

From there, my workflow was:

1. **Extract and filter saved content:** Identify relevant travel recommendations and remove unrelated posts.
2. **Give the trip-planning prompt:** Share my travel preferences, family circumstances, and instructions to prioritize comfort and practicality over maximizing attractions.
3. **Constrain:** Plan around the group's mobility, age mix, rest needs, and already-booked logistics.
4. **Authorize access to existing bookings:** Allow read-only access to my email for flight and hotel confirmations, without permission to send emails.
5. **Research feasibility:** Check opening hours, ticket requirements, family suitability, crowding, and other hard constraints.
6. **Plan routes and transportation:** Group attractions geographically, research each day's route from the hotel through multiple stops and back, and compare trains, taxis, and other practical options.
7. **Decide:** Review uncertain information, evaluate tradeoffs, and decide what to keep or book. The agent could assist with simple reservations requiring only my name and email, but I handled payments and more sensitive actions myself.

### What Muse extracted from my saved content

![Muse organizing my saved Tokyo travel recommendations](muse-saved-recommendations.jpeg)

*Example from my experiment: Muse helped organize my saved Instagram travel recommendations into places relevant to Tokyo.*
See the [sanitized nine-day itinerary](9-day-tokyo-itinerary.md) for how the recommendations were organized, including optional stops and tradeoffs.

## What felt different from regular ChatGPT chat

I tried both ChatGPT and Muse with the same basic trip information: destination, travel dates, lodging location, family circumstances, and travel preferences.

With regular ChatGPT chat, the research was more ad hoc. I'd ask about a particular attraction, review the answer, then ask about another place or route. I was effectively coordinating the research myself through a series of follow-up questions.

With Muse, I could give the broader planning instructions once and have it coordinate research across multiple days, including routes, opening hours, websites, translations, and alternatives. It felt closer to delegating the research to a travel assistant rather than asking a chatbot individual questions.

The important caveat is that I didn't provide ChatGPT with the same saved content **nor test an equivalent ChatGPT agent workflow.**

So this wasn't a controlled model comparison. It was a comparison of the two workflows I actually used.

## How much control did I give the agent?
I was happy for Muse to do research and help with straightforward bookings, but I didn't want to hand over the whole planning and booking workflow.

My boundary was simple: no bank account, credit card, or payment information. I gave Muse read-only email access to find existing flight and hotel confirmations, but not permission to send emails. I was comfortable letting it submit my name and email for straightforward website reservations; if something required payment or more sensitive information, I completed the purchase myself.

That limited what the agent could finish autonomously. I'm happy with that tradeoff. A reservation can still have cancellation or no-show consequences, so I wouldn't treat every no-payment booking as risk-free either.

## What I learned from the experiment

The biggest takeaway was how much the **starting information** mattered. As a rough check, I counted which suggested sightseeing spots made it into my final itinerary: I kept approximately **80% of Muse's suggestions** when it worked from my saved recommendations and personal context, compared with around **5% from a generic itinerary I requested in regular ChatGPT chat.** Though this wasn't an apples-to-apples comparison because the tools had access to different personal context and workflows..

I finished planning in roughly **two days, versus roughly two weeks** I would typically spend on a trip like this (based on how long I've typically spent planning similar trips). 

Comparing booking options in Traditional Chinese and English also helped me save about US$100 in discounts.

And during the trip, I didn't encounter problems with the planned routes or attraction opening hours, which is encouraging real-world feedback on the itinerary's practical accuracy.

**Would I recommend trying Muse for trip planning? Yes—especially if, like me, you have hundreds of saved Instagram travel recommendations that you've never gotten around to organizing.** I wouldn't automatically connect every personal account or delegate payments, though.

Letting an AI agent do the tedious work without giving up the final decisions—that's what I liked most about this experiment.

## Privacy and publication choices

For this public version, I removed the specific travel details, such as hotel, flight numbers, flight times, travel dates and other identifying booking data. The attached private HTML source and its embedded imagery are **not** included. Relative day labels and public attraction names remain to show the actual planning logic.

The text is a documented example, **not a current travel guide**. Prices, schedules, admission rules, transport options, accessibility, and booking policies may change and require official-source verification.

## Full personal narrative

This companion [Substack article](https://mypmjournal.substack.com/p/i-used-muse-to-plan-my-tokyo-trip?r=931ejo&utm_campaign=post&utm_medium=web&showWelcomeOnShare=true) covers more details about why I tried this workflow and how it felt to use it. 

## Reuse

You can adapt the prompt for your own trip, but only grant access to accounts and actions you are comfortable authorizing. A copied prompt does not grant integrations or permissions by itself. 
