# Variation 1.1.1
2/25

* First message contains link, all others do NOT.
* What to include in first message ([customize attachment](https://api.slack.com/docs/attachments
) in Slack unfurling )
pretext: 'I just started tracking:'
title + title_link: npr story headline/title with npr story url
text: 'Published' + npr story published date + 'at' npr story published time

Note: In Slack, large images will be resized to a maximum width of 400px or a maximum height of 500px, while still maintaining the original aspect ratio. This happens automatically with Slack unfurling of links (fetching the first available image).

![Carebot Slack messaging UI 1.1.1](https://www.dropbox.com/s/zefout1y7jufors/carebot-slack-1.1.1.png?dl=1)

# Version 1.0

![Carebot Slack messaging UI 1.0](https://www.dropbox.com/s/s3nqtge6yttcv1m/carebot-slack-1.0.png?dl=1)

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

# Variation 1.1

![Carebot Slack messaging UI 1.1](https://www.dropbox.com/s/lnku4sk7r5h7kbi/carebot-slack-1.1.png?dl=1)

Possible variation to include the first graphic from the story. It would help confirm the graphic has been successfully published (for stories where graphics author is not responsible for publishing). Also a secondary validation that graphic is displayed as expected. It additionally helps break the flow of messages to indicate a new cycle of tracking is starting.

# Variation 1.2

![Carebot Slack messaging UI 1.2](https://www.dropbox.com/s/94100d5fg36qt0w/carebot-slack-1.2.png?dl=1)

Possible variation displaying an indicator of which message out of the total messages for a given story, to offer a sense of place in the progression.