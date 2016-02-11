    Phase One — Iteration Review 2
    February 11, 2016
    Livia, Matt, Brian, David

## What We Accomplished
* Completed tracker component
* Completed bot interaction design - notifications content and flow
* Started sending data to GA
* Started Slackbot
* Started documentation for metrics, set-up and workflow
* Server access? (in progress)

## Today's Plan
1. Walk through tracker (Matt)
2. Walk through interaction design (Livia)
3. Discuss what we need done by the next iteration review (all)
4. Address the open questions below (all)

### Notes
**Tracker**

* Do we trigger the graphics tracker only when the whole graphic is in full view or a part or a specific amount/percentage? A: Capture partials (any) because graphics can be larger than the viewport in several circumstances, specially in small screen sizes.
* CMS integration is working but erratically; Matt will add instrumentation to diagnose why.
* Long-term an alternate approach may be more suitable with Pym.js doing more of the work within the graphic rather than on the parent page. Current approach appropriate for current scope.
* Matt will send David code for review; David will send any notes
* Slack bot: Matt used a python wrapper which responds to a simple query and reports back a metric. (demonstrated live)
* Do we need to have metrics reported before 4-hour window? A: No user demand for these story types. 
* David asks that we check if the reporting window is less than 4 hours (likely yes, specially for GA properties with lower volumes like apps)
* Is there any interest in showing aggregate graphics on view metric for a day? A: Maybe when people first login in the morning, "yesterday, # people spent n hours with NPR graphics!" — unclear value. David thinks it bums him out :/ Aggregate number outside of a story and not for comparison is hard to contextualize, doesn't really offer an insight. Revisit.
* Deployment strategy: Matt will send David key; David will set him up with server/DB. Graeae existing server and DB will be repurposed.
* Reviewed Brian's [RSS idea](https://github.com/thecarebot/carebot/issues/40#issuecomment-182936723) for the future. To be consider in the next phase, assess speed of implementation.
* Carebot team break chant? "Take care!" #insertsadtrombone

## Next Iteration (2/18)
* Fix embed code not working in Seamus
* Real stories tracked by end of this week
* Hook up and deploy to server
* Get Carebot to read from spreadsheet
* Have Carebot calculate the indicator it reports
* Iterate wording and timing of messages
* Determine next team, metrics and features to work on

*** 

### Questions
1. Does it make sense to do Code Switch stories next? Metric would be completion rate (good), but new feature would be dashboard and/or email, not Slack bot. A: Look into Education team as an option, if they are in Slack. The Two-Way (prolific, interesting to test volume of notifications), scope of story may be less in line with Carebot (which is not breaking news leaning). Maybe Arts. Come back to Code Switch later. Possibly: NPR Visuals photos and illustrations (maybe bring in HP scraper from graeae?), metrics could be complete story and linger time with + without photos.
2. Will Visuals have [moved to Slack](https://github.com/thecarebot/carebot/issues/27) with some days to spare before we introduce Carebot? Does it make sense for Graphics to move independently (they'll have to run Slack AND Hipchat) A: Slack channel created today and github integrations in place and working.
3. Now that Slack channel is set up for Graphics to start Carebot slackbot integration, do we turn off existing hipchat? A: Yes, Brian will follow up with when. Moving totebot a dependency (likely needs a day to just do it at once).