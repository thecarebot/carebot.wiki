    Phase Two — Iteration Review 2
    March 3, 2016
    Livia, Matt, Brian, David, Dan, Stephen

## What We Accomplished
* Implemented Carebot on #graphics
* Added Carebot interaction to retrieve story/graphic metric on request
* Developed tracking of story completion metric
* Added histograms!
* Established Carebot identity
* Published blog post introducing Carebot

## Today's Plan
1. Walk through tracker + Carebot in action (Matt)
2. Walk through research highlights (Livia)
3. Discuss NICAR
4. Revisit when this phase ends (due to NICAR next week) and when to have next iteration review

### Notes
* story completion metrics
* use mean, not median
* Dan: events to analytics - how many typically?
  * 1 every 10 secs up to a minute, then every min, then every 5 min
  * "impossible to scale"
* Request: # of events per use
* What are you measuring?
  * graphic visibility
  * "stories with graphics do well in other metrics, but is it because of graphic?"
  * scroll depth
  * "did people reach the end of the story?"
  * Dan: implemented mid jan, on story text div
  * ? What buckets make sense? 25/50/75/100?
  * Matt: when does it trigger?
  * buckets more interesting for mobile
* engaged completion rate
  * remove bounces
  * i.e.: people who start scrolling and finish
  * fire every time time user scrolls
     * on trigger of first scroll
* Identify stories to categorize (word count) - long, short, etc
* NICAR
   * how people classify stories
   * Dan: highlights in medium - what was the hook that got people to share
   * Dan: distro of story among other stories
   * Brian: histo of where all stories land plus where this one lands
   * How we communicate and celebrate -- tracking wording
   * Dan: can Carebot make recommendations for improvement? 
     * Stephen: predictive model with types of charts
     * need more metadata to understand graphic

## Next Iteration
* we'll reconvene after NICAR and scope our next phase.

*** 

### Questions
1. Scroll depth reporting to NPR or Viz GA property?
2. What should the scope of next phase be? (story scope, metrics, teams)
3. What do we want to have done by April 30th?