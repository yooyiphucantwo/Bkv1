SINH NHAT VY — BUILD 1/8: FOUNDATION

DEPLOYMENT
1. Extract this ZIP on your Android device.
2. Upload the contents of this folder to the root of a GitHub repository (not the outer ZIP folder).
3. In GitHub, open Settings > Pages.
4. Choose Deploy from a branch, select the main branch and /(root), then Save.
5. Open the published Pages URL in Chrome. Rotate the phone to landscape.

No npm, build step, GitHub Actions, or server is required for deployment.

CONTROLS
- Left virtual joystick: move.
- Drag on the right side: look around.
- Hold Chạy: run.
- Nhảy: jump.
- Động tác vui: a brief cosmetic camera gesture only; it has no contact or combat effect.
- Aim the centre crosshair at the blue test cube and press Chạm để tương tác.
- +10 phút: advance the in-game clock by ten minutes.
- Optional desktop test keys: WASD/arrow keys, Shift to run, Space to jump, E for the cosmetic gesture.

SETTINGS
Graphics, look sensitivity, volume, chat visibility and FPS display are stored locally in localStorage under sinhnhatvy.settings.v1.
Volume is stored for later audio integration; Build 1 does not yet play background music.

TECHNICAL NOTES
- Three.js 0.188.0 is pinned via jsDelivr import map.
- Physics is custom axis-separated AABB collision with gravity and a grounded jump.
- Interaction modules register objects through InteractionRegistry.register().
- Add future modules in js/modules/moduleList.js. Each module exports install(context).
- The game clock advances at 2.5 in-game seconds per real second while playing.
- GitHub Pages must serve the files over HTTPS; opening index.html directly as a file is not a valid test for ES modules/fetch.
- The supplied audio file is copied as provided. Confirm that the recording is cleared for public distribution before committing the public repository.

CHECKS PERFORMED
- JavaScript syntax check: passed for every module.
- Local import paths, JSON configuration, required asset folders and HTML parsing: passed.
- Standalone clock-rate/skip, floor gravity, wall collision and jump logic tests: passed.
- Browser/WebGL interaction and actual GitHub Pages runtime: not verified in this environment because the headless browser was blocked from opening the local preview server. Verify these on the published Pages site and target Android phone.

BUILD 1 LIMITS
This build contains a test room rather than the final house. Character models, story events, chat, TV playback, album import, and actual audio playback are later work.
