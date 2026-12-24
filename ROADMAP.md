# FPV Spatial Lab roadmap

**Current milestone — replay one analog flight on Windows and show where tracking fails.**

The first dataset is approximately 28 minutes of Meteor75 Pro analog DVR footage from six flights in one environment. The recordings have yet to be inspected. Keep raw footage, maps and personal paths local. Commit code, synthetic fixtures and anonymized results only.

## 0 · Prepare the six flights

- [ ] Add local data exclusions before importing footage. Index originals as F01–F06 in recording order without rewriting them.
- [ ] Record duration, dimensions, frame timing, interlacing, OSD layout, signal dropouts and any available telemetry for each flight.
- [ ] Choose a 30–60 second development clip with translation, a turn and a recognizable landmark. Mark blur and interference timestamps.
- [ ] Use F01–F04 for development, F05 for validation and reserve F06 for a final unseen flight. Freeze the split before tuning. Never treat a cut between flights as motion.

## 1 · Windows replay and visual tracking

- [ ] Set up a Python environment, PySide6 viewer, OpenCV decoder and a headless test runner. Support pause, seek and frame stepping.
- [ ] Mask stationary OSD graphics. Compare raw and masked tracking on the same clip. Check whether deinterlacing helps.
- [ ] Track features with optical flow, reject inconsistent matches geometrically and redetect after signal loss.
- [ ] Show timestamps, active tracks, inliers, processing FPS and tracking state. Export a per-frame CSV.

**Exit check** — replay the same clip twice, verify that seeking resets tracking and confirm that a simulated dropout produces a visible lost state and recovery.

## 2 · Single-flight mapping

- [ ] Calibrate the camera using the same lens and DVR capture settings. Check distortion near the edges.
- [ ] Estimate relative poses, select keyframes and triangulate a sparse map. Suppress unreliable translation during pure rotation and low parallax.
- [ ] Plot a 3D trajectory with gaps for lost tracking. Export timestamped poses and a point cloud. Label monocular scale as arbitrary until independently measured.

**Exit check** — inspect a repeated landmark and report tracking coverage, longest outage, reprojection error and drift where measurable.

## 3 · Revisit the same environment

- [ ] Build a reference map from overlapping development flights. Verify landmark matches geometrically before merging. Keep disconnected sections separate.
- [ ] Test relocalization on F05, then freeze parameters and evaluate F06 without adding its frames to the reference map.
- [ ] Record time to first localization, tracked duration, recovery time and false matches. Check repeated textures and unexpected jumps manually.

**Exit check** — publish a six-row results table with one row per flight, including failures. This tests repeat visits to one environment. Test a new location separately.

## 4 · Live analog input

- [ ] Identify the goggles or receiver and USB capture hardware. Run the replay pipeline from a live source with bounded buffering.
- [ ] Bench-test latency, dropped frames, disconnects and recovery with propellers removed. Keep mapping independent of flight controls and the pilot’s video feed.

## 5 · FPV Telemetry Lab integration

- [ ] Confirm what telemetry is actually available. Align timestamps and coordinate axes before combining video and attitude data.
- [ ] Compare visual-only and fused estimates on the same recording. Display the drone twin, trajectory and confidence. Preserve a video-only mode.

## 6 · LichtFeld reconstruction

- [ ] Export sharp, overlapping keyframes, masks and validated COLMAP-compatible intrinsics, poses and tracks. Refine offline if needed.
- [ ] Test import and GPU memory on the RTX 3080 10 GB. Compare renders with withheld views and flag gaps in coverage.
- [ ] Add a local interactive viewer. Explore progressive splatting only after live tracking meets its latency budget.

## Working agreement

Update this checklist after each milestone with the commit, test command, results and next blocker. Keep a reproducible offline replay test even after adding live capture.
