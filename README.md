# Your Life in Data

What does an app's data export really say about you? I first checked a YouTube export against a log of what was actually done, then analyzed a year of my own Instagram likes in R.

**What I found**

- **Exports leave things out.** The YouTube history kept 4 of the 6 video plays I expected. Rewatching a video replaced the earlier record.
- **My internship showed up in my likes.** Sports posts went from 0% of my likes in January to April to 17% in July 2026, when I was interning at FOX Sports during the World Cup.

**Tools:** R, tidyverse, jsonlite, gt, Quarto. The work covers nested JSON, regular expressions, time zones, and joins.

**Privacy:** the raw data, my class schedule, and other people's usernames are left out, so `project.qmd` won't render without them.

Made for STAT 133 at UC Berkeley, Fall 2026.
