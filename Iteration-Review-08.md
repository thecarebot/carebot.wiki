    Iteration Review
    April 8, 2016
    Livia, Matt, Brian, David

## Today's Plan
* Matt's feature showcase
* Analytics questions (see end of doc)

## What We Accomplished
* Identified and addressed data quality problem
* Created reference spreadsheet with stories and metrics to date
* Restructured metrics docs (in progress)
* Defined partner & next steps for code convening
* Interviewed by Nieman Lab about Carebot

## Notes

* other known issue: graphic fires well, but analytics doesn't yet, hard for 0-10 bucket (maybe make a queue)
* Place tracker in a stable central location on s3 like `carebot-tracker-0.x.js` - make it robust and future-proof
* automated testing (tomorrow all day) - david suggests checking out Jasmin and Karma (used in Elections app)

## Next Iteration Review: 4/14
* Code Convening Prep Tasks (TBD)
* Place tracker in a stable central location on s3 like `carebot-tracker-0.x.js`
* Continue and complete [all items started](https://github.com/thecarebot/carebot/wiki/Iteration-Review-06-(Phase-Four))
* Percentile completion rate
* Note: Matt off Monday/Tuesday mostly.

*** 

### Questions
1. Is there work NPR analytics has done understanding audience behaviors that we should know about?
(for example, any analysis that speaks to audience interest in certain topics or formats)
  * tagging by desks varies greatly.
2. Is there anything interesting about the behavior of users who are logged into the site?
  * just implemented universal analytics in Dec. Waiting to build up some data before diving in. Logged in users about 1%. Commenting is the single benefit for commenting.
3. Are there specific conversion funnels for .org that you monitor regularly? What are they?
  * Few. Future: Newsletters. Audio plays (new with new player). Donations less so.
4. New direction
  * How we present existing metrics in fairer ways. Dan mentions blog post considering Saber/baseball-like approach. Has started to use "completed the article" starting to get used a bit more (but there are problems with the how it's tracked, i.e.: if there is a list, it's not included). 
  * Dan likes presenting pageviews with mean of stories or "doing better than 90% of stories", etc. Unable to do it at the topical level due to the tagging problem highlighted above. answer the "where am I" in the curve. heavy-weight versus light-weight version of status.
  * Dan: indicate whether or not it was promoted on FB/HP.
  * David: Think about volume
  * Brian: Call an outlier an outlier instead of "winner" or "loser"
  * Dan: How big is the audience for a given story - NYT is exploring how to do this.
