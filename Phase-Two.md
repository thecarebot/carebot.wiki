# Phase Two: Story Completion!

### Objectives
1. Add story completion rate to reporting on graphics stories via slackbot notifications
2. Learn from and iterate on Phase One
3. Plan Phase Three

### Scope
* Stories: stick with graphics stories
* Metrics: New 'Story Completion Rate' indicator, using new 'scroll depth up to comments' metric - [will be documented in detail](https://github.com/thecarebot/carebot/blob/master/metrics.md)
* Features: Same end-to-end data collection, storing, reporting, notifying as slackbot (adding DB)

### Notes
* Idea 1: focus on NPR Visuals picture desk:
  * carebot tracker needs to be included in the stories
  * method to identify what stories were touched by NPR Visuals Pic desk (auto detect most desirable versus cat party form)
  * figure out how to route the stories to the right channel (implement story taxonomy or something simpler now ie: deducing from the API)
  * should we do individual story notifications or summaries of multiple stories over time?
  * picture stories has two controls/comparison: no photos and photos someone else touched.
  * What are we measuring and why? Picture effectiveness?
* alternate idea: completion rate on graphics stories instead of adding new scope of stories
* Danielle would be interested in completion rate in graphics - maybe she can add tracking to all her stories for a control.
* Engaged completion rate - people who started and finished a written story.
* Ideas: if scroll event happens "fast" throw it out, if no scroll event, throw it out. = how to identify someone is really reading.
* See if anyone has tried to do this :) Eads will send some ideas (scrolling libraries) - waypoints
* a good output of the project: stand-alone functions to track specific things

### Success metrics (for this phase)
* Lessons learned from technical challenges (what worked/didn't).
* Assess impact on team celebration and their discussions of stories published.
* Occurrences of team taking actions to tweak/adjust story based on metrics feedback.
* Defined scope for Phase Three (unknown)