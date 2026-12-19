# Game engines, tall phones and Play's screenshot limits

## Play rejects screenshots taller than 2:1
Play Console requires each screenshot's long side to be **at most twice the short side** (min 320 px, max 3840 px per side). Modern phones and emulators are around 9:19.5 to 9:20 (e.g. 1344×2992, 2.23:1), so raw captures from them are rejected.
- Capture at 9:16 by resizing the emulator screen for the session, then putting it back:
  ```bash
  adb -s emulator-5554 shell wm size 1080x1920
  adb -s emulator-5554 shell wm density 420
  # … capture …
  adb -s emulator-5554 shell wm size reset
  adb -s emulator-5554 shell wm density reset
  ```
  Put the reset in a `finally` so a failed run doesn't leave the emulator resized.
- Save the final images as 24-bit RGB PNG or JPEG. Play refuses images with an alpha channel, and so do some upload paths for the feature graphic.
- Phone screenshots: 2–8. At least 4 at ≥1080 px are needed for some featuring.

## Engines that Espresso/XCUITest can't drive (Unity, Godot, Unreal, Flutter-on-canvas)
`screengrab` and `snapshot` drive native views. A game renders into one surface, so UI tests can't find buttons. Instead:
1. **Test-only launch extras.** Have the game read intent extras in debug/test builds and jump straight to a screen with seeded state:
   ```bash
   adb shell am start -n <pkg>/<activity> -e screen shop -e coins 260
   ```
   Compile this out of store builds (see the submitting-android skill's game-engine reference); the player activity is exported.
2. **Scripted input** for what the jump can't set up: `input tap x y`, `input swipe x0 y0 x1 y1 ms`.
3. **Holding a gesture during capture.** `input motionevent DOWN x y` / `MOVE x y` … then `exec-out screencap -p`, then `UP`. This keeps a press-and-hold state (squish, drag, charge-up) on screen while the frame is grabbed.
4. **Clean, repeatable state.** Clear the app's data (`pm clear <pkg>`) at the start of the run, **on an emulator only**: it wipes the user's saves. Make the script refuse a non-emulator serial.
5. **Frames that vary between runs** (physics, mixing, particles): grab several frames in a loop and score each with a cheap image metric (hue, colour share, brightness), then keep the best. For example, "mostly turned colour X but streaks of Y still visible". This beats hand-tuned sleeps.

## Captioned frames without frameit
`frameit` needs device-frame assets and Apple-style layouts. A small Pillow script is often simpler for Android:
- Brand-coloured ground at 1080×1920, a 1–2 line caption at the top in the app's display font, and the capture scaled to ~78% width with rounded corners, a white rim and a soft shadow.
- Split a long caption into the two lines with the most even widths, to avoid a lone word on line two.
- Captions: verb-led benefit, ≤ 5 words where possible, no "free"/"best"/"#1".
- Leave out screens that show third-party logos (share-target icons, social buttons): they're trademarks in store art.
