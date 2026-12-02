# 0020 — Clear reward state: gray still, orange button, no Skip, store click from 15 s

Date: 2026-12-02. User decision. Amends 0008 (store click), 0018 (frozen content) and 0019 (Skip stays gone).

Problem: at 30 s the video kept playing at full brightness. Some promo videos show their own green buttons, and the download panel's store button is green too, so "Earned! Close" (also green) was hard to find. Skip came back after the reward, and a reward could be lost while the player was in the store.

- **Frozen gray still**: when the reward is earned, the video pauses on its current frame (sound stops), which is shown gray and dimmed (`PromoUI.StillBrightness` 0.45; a CPU read-back of the frame, so no shader to ship). The offline slideshow stays on its current slide, also gray. If the read-back fails, the image is only tinted dark. The watch clock keeps running while frozen, so the 10 s auto-close (0018) still fires.
- **Orange "Earned! Close"** (`PromoUI.EarnedColor`), never the green of the store buttons (`PromoUI.StoreColor`).
- **Skip stays gone** after the reward. Only × and "Earned! Close" remain.
- **After the reward, every way out is Completed** (`WatchClock.Settle`): ×, "Earned! Close", auto-close, a Skip tap that still lands, a playback error, or the overlay being destroyed (scene change). Before, a scene change reported Failed "destroyed".
- **Store click earns the reward from 15 s watched** (`WatchClock.StoreClickRewardAfterSec`). The ad then closes as Completed *before* the store opens, so the host grants the reward while the game still runs. Coming back hours later, or the OS killing the app in the background, can't lose it. A click before 15 s (possible only in the offline slideshow, whose store button shows from 0 s; the video's download panel starts at 25 s) opens the store, and the ad stays open and paused as before (0014). `promo_earned` gets prop `byStoreClick`.

## Risk (accepted by the user)

Between 15 s and 30 s, a store click now gives the reward before the watch time is reached. Apple 3.2.2 and Google Play policy forbid rewarding installs or install-like actions. This deviates from the "reward for watching only" rule in 0008. The user chose it over losing rewards. The click only shortens a watch of at least 15 s, and it never depends on an install. If a store review flags it, set `StoreClickRewardAfterSec` to the reward time (30 s), which brings back the pure "watching only" rule.
