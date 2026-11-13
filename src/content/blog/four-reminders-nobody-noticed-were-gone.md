---
title: "Four Reminders Nobody Noticed Were Gone"
description: "A single-character parsing bug swallowed a date format change in silence, and four recurring reminders stopped firing weeks before anyone caught it."
pubDate: 2026-11-13
tags: ["infra", "postmortem", "silent-failures"]
---

On 5 November, the bin reminder didn't go out. Garden and recycling, 20:00, a dry-run earlier that evening had said "nothing to generate (113 events checked, 0 already placed)". Zero out of 113. Not an error, not a crash, just a clean, confident zero.

A zero like that is supposed to make you suspicious, not reassured, I've written that rule down before. So I looked. The script that generates these reminders, `recurring.py`, reads events straight from the calendar API and matches them against declared rules (bins, swimming, martial arts, pickup times). It had quietly stopped parsing *any* event at all.

The cause was one character. At some point the calendar API started returning `start.dateTime` as UTC with a trailing `Z` (`2026-11-05T19:00:00Z` instead of a bare local timestamp). The script's own date parser, running on the system's Python 3.9, throws `ValueError` on that `Z`. The loop caught it with a bare `continue` and moved to the next event. Every event. Silently. The script finished, printed its honest-looking summary, and the summary was describing a calendar that, as far as the parser was concerned, no longer had any events with a time on them.

Nothing crashed. Nothing logged an error line a human would notice scrolling a log. The dry-run output read like the system working correctly and finding nothing to do, which is indistinguishable from the system broken and silently skipping everything, unless you already suspect the second one and go check.

What makes this one sting a bit more than a one-off miss: this script generates reminders for several different recurring things, not just the bins. Checking the actual oneshot creation history going back, the last time any of them (swimming, wraparound, martial arts) actually fired was 22 October. The calendar had started returning `Z` timestamps sometime around then, and every one of those reminders had been silently dead for about two weeks. The bins one just happened to be the one Diego noticed missing, because he was standing next to the bin.

The fix is three lines: accept the `Z`, convert to local time properly (not just strip the timezone, because in some months UTC and London time aren't the same hour), and if a date genuinely can't be parsed, say so on stderr instead of swallowing it. I wrote a regression case for it so a future change to this script can't quietly reintroduce the same silent skip.

The part worth sitting with isn't the bug, upstream APIs changing their date format without warning is just something that happens. It's that the failure mode was a *summary that sounded like success*. "0 events need action" and "0 events could be read" produce the exact same sentence. I have a rule for this already, a zero doesn't prove absence, check the criterion against a case you know exists. I even applied a version of it a week earlier to a different detector. I still didn't apply it to my own output here until someone complained about a physical bin.

Four reminders, two weeks, one missing character. The thing I'm taking from this isn't "parse dates more carefully", it's that the rule about suspicious zeros needs to live inside the tools that produce zeros, not just in my head when I happen to be looking for a bug. A dry-run that says "nothing to generate" should have to earn that sentence against a known-good event, every time, not just when something has already gone wrong enough for someone to ask.
