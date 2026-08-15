# Target Access (AAC) Help Manual

_Last updated: v1.8_

## Purpose

Target Access (AAC) is a browser-based AAC access demonstration and assessment tool. It lets a student, instructor, or clinician compare physical access methods by asking a user to acquire visible targets on a screen. The app records target-acquisition time, entries into the target, errors, selections, dwell cancels, path distance, and related performance measures.

The app is designed for teaching AAC access concepts, not for making a final clinical access recommendation by itself.

## Basic workflow

1. Open `index.html` or the versioned HTML file in a modern browser.
2. Choose the access method in **Settings**.
3. Configure the target test.
4. For head-tracking modes, start the camera and calibrate center.
5. Start the test.
6. Have the user select the center start target, then the measured target.
7. Review results and export CSV or JSON as needed.

## Files

- `index.html`: launch file for local use or web hosting.
- `Target_Access_AAC_v1_8.html`: versioned standalone app.
- `HELP_MANUAL.md`: this manual.
- `README.md`: short app summary and latest updates.
- `CURRENT_UPDATES.md`: cumulative update log.

## Running the app

### Local use

Unzip the package and open `index.html` in a browser. Chrome and Edge are generally the most reliable for camera-based head tracking.

### Hosted use

Upload the package contents to a static web host such as GitHub Pages. Keep `index.html` at the root of the hosted folder.

Camera access is more reliable when the app is served through HTTPS or localhost.

## Access methods

### Pointer click / touch

The user moves a mouse, trackpad, touchscreen pointer, or stylus to the target and clicks or taps. Off-target clicks are counted as errors.

### Head tracking + dwell

The webcam controls a visible head cursor. The user moves the cursor into the target and holds it there until the dwell timer completes. If the cursor leaves the target before the dwell time is reached, the dwell timer cancels and resets.

### Head tracking + switch

The webcam controls aiming. The user moves the cursor into the target and activates a switch. Space, Enter, or the on-screen Switch button can serve as the switch input.

### Single-switch timing

A selector moves horizontally across the screen. The user presses Space, Enter, or the Switch button when the selector crosses the target.

## Head-tracking setup

1. Go to **Settings**.
2. Select **Head tracking + dwell** or **Head tracking + switch**.
3. Press **Test camera** to confirm that the browser can access the webcam.
4. Press **Start camera**.
5. Sit comfortably with the face visible.
6. Press **Calibrate center** while looking forward.
7. Confirm that the dark head cursor moves across the test field.
8. Start the test.

If the camera fails, open the app in a standalone browser tab rather than inside a preview frame. Also check browser camera permissions.

## Default 25-trial quadrant test

The default test is the **25-trial quadrant set**.

It includes five measured targets in each of five regions:

- Upper left quadrant
- Upper right quadrant
- Lower left quadrant
- Lower right quadrant
- Middle region

Each measured trial is preceded by a center start target. This makes each trial a center-to-target acquisition task.

The first five measured targets provide the region anchors:

1. upper-left corner edge
2. upper-right corner edge
3. lower-left corner edge
4. lower-right corner edge
5. middle anchor

The remaining twenty measured targets are randomly distributed within their assigned regions. For the four outer quadrants, the set includes edge and interior targets. For the middle region, targets are randomly distributed around the middle.

## Dwell behavior

In head tracking + dwell mode:

- Cursor enters target: dwell begins.
- Cursor stays inside target: dwell progresses.
- Cursor leaves target before completion: dwell cancels and resets.
- Cursor re-enters target: dwell starts again from zero.
- Dwell reaches the set dwell time: target is selected.

Version 1.8 strengthens this behavior so stale dwell animations are cancelled and each re-entry creates a new dwell attempt.

## Test settings

### Target test

Choose the target distribution. The default is the 25-trial quadrant set.

### Access method / task mode

Choose the input and selection method.

### Number of measured targets

For the default 25-trial test, this value is fixed at 25. Other modes may allow manual adjustment.

### Target side length

Controls the size of the square target.

### Dwell time

Controls how long the cursor must remain inside the target in dwell mode.

### Switch selector speed

Controls the speed of the moving selector in single-switch timing mode.

### Test label and participant/device

Optional labels that are included in exported data.

## Results

The app reports:

- elapsed time
- total acquisition time
- completed targets
- correct targets
- errors
- accuracy
- mean time per target
- median time per target
- selections
- target entries
- path distance
- switch timing error

The results table includes per-target location, time, errors, entries, selections, path distance, and switch timing error.

## Exports

Use the **Results** tab to export:

- CSV
- JSON
- copied summary text

Exports include target locations, settings, access method, participant/device labels, and trial-level results.

## Troubleshooting

### Head cursor stops controlling the test

Check that the camera is still active and that the face remains visible. If the cursor leaves the target during dwell, the app should cancel and reset dwell automatically. Re-entering the target should restart dwell.

### Dwell does not complete

Reduce dwell time, increase target size, or reduce head-tracking sensitivity. Too much jitter may cause repeated dwell cancels.

### Camera does not start

Use a standalone browser tab. Camera features may be blocked in embedded previews. Use HTTPS, localhost, or a browser that allows local file camera access.

### Switch does not work

Click inside the stage area first so the browser has keyboard focus, then press Space or Enter. Hardware switches should be configured to send Space or Enter.

## Teaching use

A useful classroom sequence is:

1. Run pointer/touch first as a low-barrier baseline.
2. Run head tracking + dwell with a long dwell time.
3. Reduce the dwell time and discuss speed-accuracy tradeoffs.
4. Run head tracking + switch and compare aiming from selection.
5. Review the target map to identify easier and harder areas of the screen.
