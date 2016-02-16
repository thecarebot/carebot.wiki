# Version 1

![v1](https://www.dropbox.com/s/lryy35o070s0nyk/carebot-slack-v1.png?dl=0)

## Notes
Carebot is implemented in Slack as a bot account (automatically displaying the “BOT” tag), but for [Phase One](https://github.com/thecarebot/carebot/wiki/Phase-One) implementation is broadcasting only (no 2-way interactions). 

There will be 9 notifications per story tracked: The 1st to indicate tracking has begun, 2nd through 8th to provide metrics, 9th to indicate cycle is done.

## Specifications

First notification:
* Intro text with line break
* Full story headline with link to public story URL
* Published date and time

All other notifications:
* Notification text from template
* Project title linked to public story URL
* Text of project title truncated after 5 words; ellipsis added.
* Metric value and unit highlighted in bold

Pacing and frequency:
* 1st message triggered by story tracking (immediately sent)
* 2nd message, tracking start + 4 hours
* 3rd message, tracking start + 8 hours
* 4th message, tracking start + 12 hours
* 5th message, 1st day midnight + 10 hours
* 6th message, 1st day midnight + 15 hours
* 7th message, 2nd day midnight + 10 hours
* 8th message, 2nd day midnight + 15 hours
* 9th message, immediately after 8th message