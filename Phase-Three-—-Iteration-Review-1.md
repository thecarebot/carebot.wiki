    Phase Three — Iteration Review 1
    March 18, 2016
    Livia, Matt, Brian

## What We Accomplished
* refactored Carebot, made if more modular/easier to work with.
* page depth tracker delivered to Aly for implementation.
* completed v1 of [on-demand graphic + stories comparison histograms](https://github.com/thecarebot/carebot/issues/154)
* completed v1 of [on-demand story tracking from slack](https://github.com/thecarebot/carebot/issues/159)
* started: [help slack command](https://github.com/thecarebot/carebot/issues/158)
* Made buttons, gave away buttons ;)
* Ran [fruitful metrics discussion](https://thecarebot.github.io/NICAR-metrics-for-journalism/) at NICAR.
* Connected with journalists interested in Carebot (interviews, etc).
* Launched [Carebot blog](https://thecarebot.github.io/); published 3 posts.
* Set up core documentation for [metrics](https://thecarebot.github.io/metrics).
* Cleaned up design files, [made them public](https://github.com/thecarebot/thecarebot.github.io/tree/master/carebot-ui). UI design now with change log :+1: 
* Agreed on weekly iterations from now on.

## Today's Plan
* Matt showcasing features
* Discuss [Code Convening](https://docs.google.com/forms/d/1EoJ_imloJke4aIkt4zYzNBGbCagHO9q7W9T2yM_rIFc/viewform) - conflict with Knight Foundation event. See [calendar](https://docs.google.com/spreadsheets/d/10oSfifcwn-7jIZUUEWPrgSwQqyc_6aEeqypuznx7kSI/edit?usp=sharing). Options: pass, do it a) document the process of creating a tracker or b) bring a newsroom person to implement Carebot in their setting + document process of creating a tracker
* Discuss Phase Four

### Notes
* Feature showcase
   * Went from means to medians
   * Shows which stories the graph appeared in.
   * To-do: [Add plus after labels to make bins clearer](https://github.com/thecarebot/carebot/issues/163)
   * To-do: [Create 0-9 bucket](https://github.com/thecarebot/carebot/issues/164) 
   * To-do: [Consider "people who have even saw the graphic" measure](https://github.com/thecarebot/carebot/issues/165)
   * To-do: [Explore how to many histograms more visually distinct/clear](https://github.com/thecarebot/carebot/issues/166)
* Code Convening
   * Let's do it! document + work with local newsroom on implementation.
   * Livia will reach out to Ryan + fill out form.
   * Texas Tribune ideal partner (know they are a python shop, have the chops, etc).
   * See if Statesman has similar capacity/interest.
   * Matt can go to Austin.
* Phase Four
   * Scroll depth data available; notifications
   * revised comparison charts
   * add zero-nine bucket 
   * dogfooding on Carebot blog (pull out of pym rig, work standalone in blog page)
      * figure out if separate GA account works or not
      * figure out how to separate from graphics rig
      * figure out if we need a separate carebot integration on slack
   * Move on from Google Charts; consider alternatives (PyCharts, etc) 
* Beyond Phase Four:
   * refine the conversation UI; document lessons learned.
   * finish metric: engaged completion rate (implement tracking, notification, documentation)
   * add a new metric: ____
   * add a new feature: email summary
   * add new story scope: new desk?

## Next Iteration Review: 3/24
* Scroll depth data available; notifications implemented
* revised comparison charts
* add zero-nine bucket to visibility tracker
* "Dogfooding" Carebot on Carebot blog (pull out of pym rig, work standalone in blog page)
   * figure out if separate GA account works or not
   * figure out how to separate from graphics rig
   * figure out if we need a separate carebot integration on slack
* stretch goal: Move on from Google Charts; consider alternatives (PyCharts, etc) 
* Blog posts: technical/GA lessons, others as time allows

*** 

### Questions
1. Scroll depth reporting to NPR or Viz GA property?
2. What should the scope of next phase be? (story scope, metrics, teams)
3. What do we want to have done by April 30th?