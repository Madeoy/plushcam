# PlushCam: session notes (updated Dec 14, 2026)

Live at madeoy.github.io/plushcam. The latest push is **v8 · 12-14**, shown in the bottom-right corner of the app.

## How the app works (index.html)
1. **Detect bears.** The COCO-SSD AI model finds bear boxes on a small copy of the frame (`detect()`). It runs fast when the phone is still and slower when it's moving.
2. **Find the eyes** (`feat()`, inside the `// ==TRACK==` block). It looks for dark blobs in the head area of the box. A pair only counts as eyes if:
   - both are similar-sized round blobs,
   - there's a nose-sized dark blob below them,
   - one eye is near-black and the other is at least fairly dark,
   - they sit in the head, never on the chest.
3. **Track the eyes** (`track()`). Every frame, the app follows small patches around each eye, so the lids move with the camera. Pans, tilts, tilting the phone sideways and zooming are all handled.
4. **Lock and blink** (`bearBlink()`). Any camera movement drops the lock and hides the lids. Once the phone is still, the same eyes must be found 3 times (`LOCK = 3`) before the first blink. After that, each bear blinks every 1.2–3.5s, and different bears start at least 0.8s apart (`GAP`), so they never blink together. A lock also expires if the eye finder has not seen the eyes for 2.5s. When two bears are in view and one shows only one eye, that eye blinks (`oneEye()`).
5. **Draw the lids.** The WebGL shader paints fur copied from just above the eye over it. If WebGL fails, the 2D backup renderer does the same thing and recovers when WebGL comes back.

## Settings you can tune
- `STILL = 6`: shake threshold. Below this number counts as "still".
- `STILL_MS = 120`: how long it must stay still before it counts.
- `LOCK = 3`: how many matching eye finds before blinking.
- `nextBlink`: the time between blinks.

## Debug mode
Tap the **3:4** label at the top. It shows:
- **STILL / moving** and the live shake number (use it to tune `STILL`),
- **webgl** or **backup** drawing mode,
- each bear's progress from "confirm 0/3" to "LOCKED".

You'll also see a green box around each bear, and circles on the eyes: yellow while confirming, red once locked (the normal webgl mode always draws them red).

## What was fixed this session
- **Speed:** faster lock-on (smaller detection frames, AI model warm-up), and the screen no longer auto-locks.
- **Tracking:** eyes are followed every frame through camera movement.
- **Bear colors:** grey and brown bears work, not just white. Shaggy fur shadows are rejected.
- **Lid size:** lids are sized to the eye bead, not the nose.
- **Two bears:** both are handled, even when one detection box covers both.
- **Front camera:** lids are now placed correctly.
- **Backup drawing mode:** no more flat discs, and no more getting stuck in it.

## Dec 14 session: v5 to v8 (lids landing off the eyes)
Problem reported on a phone with a white bear and a gray bear: lids blinked on the chest/shoulder, one eye was right and the other below it, and the white bear blinked one eye and then stopped.
- **v5/v5b/v5c, eye check:** `beadOK()` / `eyesOK()` confirm a tracked eye is still a dark bead against the fur ring around it. `track()` drops the lock after about 7 bad frames; `bearBlink()` skips a blink if the check fails. Either eye passing is enough while tracking (a half-hidden eye was killing the white bear's lock). When the finder picks a pair, **both** eyes must pass `beadOK` and be about equally dark, and tilt is capped at 0.32 of the eye spacing (about 18 degrees, was 23). One eye on a bead and the other not for about 20 frames drops the pair. A single matched eye can no longer drag the pair more than 0.4 spacings in one frame.
- **v6, drag in test mode:** with 3:4 debug on, drag a red eye circle onto the real eye. The app locks there (`b.manual`), the finder leaves those eyes alone, and the status line prints how far you moved each eye in eye-spacing units (`moved L(..) R(..)`). Read these numbers back to see how the finder is wrong.
- **v7, tap to place:** works with test mode on or off. Tap one eye, then its partner within 8s. Each tap snaps to the darkest bead within about 45 screen pixels and measures its size. The pair locks by hand, per bear, so two bears are set separately. Tapping near a bear's old pair replaces it. A manual lock is cleared if the tracker loses the eyes.
- **v8, remembered layout:** every real two-eye pair stores its spacing and angle (`b.memo`). If a bear later falls back to one eye, the finder looks for the partner where that layout puts it and restores the pair if it finds a dark bead.
- **Blink timing:** unchanged. Each bear has its own random timing and different bears start at least 0.8s apart.

### Still open
- White bear sometimes falls back to one eye (and a single bear in one-eye mode does not blink at all) when the other bear leaves the picture. v8 should help; untested on a phone.
- Nothing from the phone can be seen from the computer. Plan: turn on USB debugging, install adb (Android Platform Tools) here, and take screenshots or recordings of the 3:4 overlay while testing.
- Tap placement and drag are written for the back camera mapping; the front camera mirror mapping is untested.

## Known limits / next ideas
- v4 was tested by feeding a phone screen recording into desktop Chrome as a fake camera. Two-bear scenes were stitched from that recording. v4 is not yet tested on a phone or with two real bears.
- One-eye blinking needs two separate detection boxes. Eyes tilted more than about 23 degrees are no longer matched.
- Bear detection depends on COCO-SSD, so very far-away bears may not be spotted.
- A plush owl with a light-colored beak may not pass the nose check.
- The shutter, VIDEO and thumbnail buttons have code behind them, but they're untested.

## Publishing
`git push` from the PlushCam folder (address bar → `cmd` → `git push`). The site updates in 1–2 minutes. Then fully close and reopen the app.
