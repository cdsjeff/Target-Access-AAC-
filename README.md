# Target Access (AAC)

Target Access (AAC) is a single-file browser app for demonstrating and testing AAC physical access methods. It supports pointer/touch target acquisition, webcam head tracking with dwell, webcam head tracking with switch selection, and single-switch timing.

## Package contents

- `index.html`  
  Launch copy of the current app file.

- `Target_Access_AAC_v1_8.html`  
  Versioned standalone app file.

- `HELP_MANUAL.md`  
  Continuously updated help manual.

- `CURRENT_UPDATES.md`  
  Revision log to append with each new version.

- `README.md`  
  This summary file.

## How to run

Open `index.html` in a modern browser.

For camera-based head tracking, use a standalone browser tab. Camera permission is most reliable through HTTPS, localhost, or a browser context that permits local-file camera access.

## Latest updates: v1.8

- App renamed to **Target Access (AAC)**.
- Added a default **25-trial quadrant set**.
- The test includes five measured targets per region:
  - upper left,
  - upper right,
  - lower left,
  - lower right,
  - middle.
- The first five measured targets are the corner/center anchors.
- Remaining targets are randomly distributed within their assigned regions.
- Repaired dwell monitoring in head tracking + dwell:
  - dwell begins when the pointer enters the target,
  - dwell cancels and resets when the pointer leaves,
  - dwell restarts from zero when the pointer re-enters.
- Added updated help and revision files.

## Notes

The app is designed for AAC teaching and demonstration. It is not a standalone clinical diagnostic instrument.
