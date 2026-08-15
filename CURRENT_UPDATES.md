# Current Updates

This file is intended to be appended with each revision.

## v1.8 — renamed app, 25-trial quadrant test, and dwell reset repair

- Renamed the app to **Target Access (AAC)**.
- Added the default **25-trial quadrant set**.
- The 25-trial set includes five targets in each of five regions: upper left, upper right, lower left, lower right, and middle.
- The first five measured trials present the corner/center anchor targets.
- The remaining measured targets are randomly distributed within their assigned regions.
- Each measured trial is preceded by a center start target.
- Strengthened dwell behavior for head tracking + dwell:
  - entering a target initiates dwell,
  - leaving the target cancels and resets dwell,
  - re-entering the target starts dwell again from zero,
  - stale dwell animation frames are cancelled.
- Added target-region labels to the existing trial metadata through `targetRole` and `locationLabel`.
- Updated the help manual and README.
- JavaScript syntax validated.
