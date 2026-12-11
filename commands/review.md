---
description: Review your connected X ad accounts with X's own metrics, an audit, budget pacing, bids and wasted spend. The review only reads.
---

Follow the `x-review` skill.

If the customer typed something after the command, use it to choose the ad account,
the campaign or the dates, and do not ask for it again: $ARGUMENTS

Offer the `x-ads-traffic` skill when the customer wants to see what X's clicks became
on their site in Google Analytics (GA4), and the `x-changes` skill when they want a
pause, a resume, a budget or a bid changed, proposed first and made only on their yes.

If `x_get_context` is not among your tools, that proves nothing, because the connector's tool list can be cached or out of date: call it anyway, and report the connection from its answer. If it cannot be called, the X sign-in is not done: say so, give the sign-in steps for the client in use (the `setup` command lists them), and never describe an X account you did not read.
