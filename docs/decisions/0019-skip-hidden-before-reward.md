# 0019 — Skip hidden in the last second before the reward

Date: 2026-11-29. User decision.

- The top-left Skip ("Overslaan") disappears 1 s before the reward (so at 29 s with the 30 s timeline) and stays hidden until "Earned! Close" ("Verdiend! Sluiten") appears. A tap meant for the reward can't turn into a Skip that loses it.
- ~~Once earned, Skip is visible again~~ Superseded by 0020: Skip stays gone once earned.
- Fixed in the package (`WatchClock.SkipHiddenBeforeRewardSec`), not a catalog rule. Video and offline slideshow alike (shared `WatchClock`).
