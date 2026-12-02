# 0020 — Clear reward state: gray still, orange button, no Skip, store click from 25 s

Date: 2026-12-02. User decision. Amends 0008 (store click), 0018 (frozen content) and 0019 (Skip stays gone).

Problem: at 30 s the video kept playing at full brightness. Some promo videos show their own green buttons, and the download panel's store button is green too, so "Earned! Close" (also green) was hard to find. Skip came back after the reward, and a reward could be lost while the player was in the store.

- **Frozen gray still**: when the reward is earned, the video pauses on its current frame (sound stops), which is shown gray and dimmed (`PromoUI.StillBrightness` 0.45; a CPU read-back of the frame, so no shader to ship). The offline slideshow stays on its current slide, also gray. If the read-back fails, the image is only tinted dark. The watch clock keeps running while frozen, so the 10 s auto-close (0018) still fires.
- **Orange "Earned! Close"** (`PromoUI.EarnedColor`), never the green of the store buttons (`PromoUI.StoreColor`).
- **Skip stays gone** after the reward. Only × and "Earned! Close" remain.
- **After the reward, every way out is Completed** (`WatchClock.Settle`): ×, "Earned! Close", auto-close, a Skip tap that still lands, a playback error, or the overlay being destroyed (scene change). Before, a scene change reported Failed "destroyed".
- **Store click earns the reward from 25 s watched** (`WatchClock.StoreClickRewardAfterSec`), the moment the video's download panel appears. The ad then closes as Completed *before* the store opens, so the host grants the reward while the game still runs. Coming back hours later, or the OS killing the app in the background, can't lose it. A click before 25 s (possible only in the offline slideshow, whose store button shows from 0 s) opens the store, and the ad stays open and paused as before (0014). `promo_earned` gets prop `byStoreClick`.

## Store risk

A first draft used 15 s. The user moved it to 25 s because of the store-policy risk: Apple 3.2.2 and Google Play forbid rewarding installs or install-like actions. At 25 s the player has watched 25 of the 30 s, and the click can save at most the last 5 s. It is not an install reward: nothing depends on an install. If a store review flags it anyway, set `StoreClickRewardAfterSec` to the reward time (30 s), which brings back the pure "reward for watching only" rule from 0008.
