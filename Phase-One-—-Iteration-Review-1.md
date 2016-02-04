    Phase One — Iteration Review 1
    February 4, 2016
    Livia, Matt

## What We Accomplished
* Completed technical set up, project logistics, collaboration decisions, background reading.
* Started the tracker component
* Started bot interaction design - notifications content and flow
* Adjusted scope for [Phase One](https://github.com/thecarebot/carebot/wiki/Phase-One)
* Selected 'Linger Rate' metric to focus on
* Discussed Phase Two possibility with Tasneem from Code Switch

## Today's Plan
1. Walk through the Carebot tracker (Matt)
2. Walk through the notification messages draft (Livia)
3. Discuss what we need done by the next iteration review (all)
4. Address the open questions below (all)

### Notes
**Tracker**

* [What happens if a user goes back to a graphic?](https://github.com/thecarebot/carebot-tracker/issues/15) A: Add to already logged time (cumulative)
* What are the increment buckets? A: Same as originally used by Tyler. 1 minute is a long time to look at a graphic, but we'll see what the data tells us. It may be better (later) to keep to 10 sec increments from zero to 1.5 or 2 minutes.
* What is there is more than one graphic per page? A: tracker tracks graphics individually. 1+ situations become more complex on the notification side but not on tracker.
* Are there other page events we should track? A: Maybe things like next button in case graphic is in a slideshow. 
* Invite David Eads to the next iteration review.

**Notifications**

* [![whiteboard!](https://pbs.twimg.com/media/CaUXQCvWEAABdaZ.jpg:small)](https://pbs.twimg.com/media/CaUXQCvWEAABdaZ.jpg:large)
* Two important factors: time of day story is published makes trigger timing a moving target to define the best/most useful timing for notifications. also, since story performance is highly dependent on promotion (HP and facebook), not having those triggers makes the metric reporting less useful. This needs to exist at some point but we can start without. 
* Do notifications get sent to individuals or the whole channel? A: The whole channel.
* Will compound notifications over days of adding new stories get overwhelming? A: Yes, that's why we need to keep the total number of updates per story manageable (current ceiling is 9). Idea: Aggregate notifications for multiple stories on 2nd and/or 3rd days (like the email would).

## Next Iteration (2/11)
* Send results to analytics server
* Start a Slackbot 
* Start on Reports (if slackbot is straightforward)
* Finalized language, volume, frequency and triggers documented
* Slack-specific presentation decision
* Coordinate a specific example to test with (first test run)
* (server access)
* Make decisions about scope of phase 2

*** 

### Questions
1. Does it make sense to do Code Switch stories next? Metric would be completion rate (good), but new feature would be dashboard and/or email, not Slack bot. A: address during next iteration review with Brian.
2. Will Visuals have [moved to Slack](https://github.com/thecarebot/carebot/issues/27) with some days to spare before we introduce Carebot? A: Disarable! Ping Brian for an ETA.
3. Are we having fun yet? A: Yes! :)