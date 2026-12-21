# Hierax - measured results and limitations

## Measured results on held-out test recordings

Every figure below comes directly from the JSON files in `results/`, produced by committed scripts from fixed random seeds. Every dataset uses a recording-level split (keeping all frames or segments from one recording in the same split so training and testing stay independent). Brackets show 95% confidence intervals (a statistical range indicating uncertainty across held-out recordings via cluster bootstrap, or Wilson intervals for independent synthetic inputs). Precision is the share of positive calls that are correct, recall is the share of true cases caught, false-alarm rate is the share of drone-free inputs wrongly called a drone, macro-F1 averages the precision-recall balance equally across classes, and mAP50 / mAP50-95 measure detection accuracy across overlap thresholds of 0.5 and 0.5 to 0.95.

| Component | Metric (held-out test set) | Measured result (95% CI) | Baseline or reference | Sample size | Source file |
|---|---|---|---|---|---|
| Radio (RF) | Drone present vs background | 98.5% (97.7% to 99.2%) | 4,400 drone, 2,000 background | 6,400 spectra | `results/rf_eval.json` |
| Radio (RF) | Drone recall on real recordings | 98.5% (97.6% to 99.3%) | - | 4,400 drone spectra | `results/rf_eval.json` |
| Radio (RF) | False-alarm rate on background | 1.6% (0.3% to 3.6%) | - | 2,000 background spectra | `results/rf_eval.json` |
| Radio (RF) | Drone type accuracy (3 models) | 51.4% (46.5% to 57.1%) | 32.8% majority class (4-class) | 4,400 drone spectra | `results/rf_eval.json` |
| Radio (RF) | 4-class accuracy (real recordings) | 66.1% (59.7% to 72.9%), macro-F1 0.699 | 32.8% majority baseline | 6,400 spectra | `results/rf_eval.json` |
| Radio (RF) | Leave-one-recording-out presence (11 folds) | 93.1% to 100.0% (94.5% unseen Phantom) | 46.0% to 69.1% model naming on seen classes | 11 recordings | `results/rf_loro.json` |
| Radio (RF) | Synthetic pure white noise called drone | 0.0% | 0.0% across 4 noise types | 300 rows per type | `results/rf_eval.json` |
| Radar | 4-class accuracy (incl. derived noise) | 90.9% (87.4% to 94.3%), macro-F1 0.909 | 32.9% majority baseline | 5,477 maps | `results/radar_eval.json` |
| Radar | 3-class accuracy (real maps only) | 89.3% (85.1% to 93.3%) | 39.9% majority baseline | 4,517 real maps | `results/radar_eval.json` |
| Radar | Synthetic white noise called drone | 0.6% (0.3% to 1.3%) | - | 1,000 maps | `results/radar_eval.json` |
| Camera | 4-class mAP50 / mAP50-95 | 0.613 (0.537 to 0.678) / 0.241 (0.206 to 0.278) | - | 4,630 frames (145 clips) | `results/camera_eval.json` |
| Camera | Frame-level drone accuracy | 75.6% (69.7% to 82.0%) | 54.8% always-no-drone baseline | 4,630 frames | `results/camera_eval.json` |
| Camera | Frame-level drone recall | 91.6% (84.5% to 96.5%) | - | 2,094 drone frames | `results/camera_eval.json` |
| Camera | False-alarm rate on birds | 32.6% (21.2% to 46.6%) | - | 1,029 bird frames | `results/camera_eval.json` |
| Camera | False-alarm rate on airplanes | 27.7% (13.5% to 44.3%) | - | 830 airplane frames | `results/camera_eval.json` |
| Camera | False-alarm rate on helicopters | 51.2% (34.3% to 67.9%) | - | 594 helicopter frames | `results/camera_eval.json` |
| Camera | False-alarm rate on empty sky frames | 57.9% (22.7% to 87.3%) | 0.0% on 250 synthetic blank frames | 178 empty frames | `results/camera_eval.json` |
| Fusion (artificial pairs) | All 3 sensors combined accuracy | 96.5% (95.5% to 97.2%), false alarms 6.9% | 98.1% RF alone, 93.0% radar alone, 76.1% camera alone | 2,000 paired scenes | `results/fusion_eval.json` |
| Fusion (single-sensor visible) | Drone recall when only 1 sensor sees the drone | 94.5% RF-only, 59.0% radar-only, 51.7% camera-only | - | 1,000 scenes per sensor | `results/fusion_eval.json` |
| Replay scenario | Presence accuracy across flight | 87.7% (85.3% to 89.8%), inside recall 99.0% | 22.5% outside alerts (RF range 1,200 m vs 900 m area) | 798 flight steps | `results/scenario_summary.json` |

**Important note on fusion** - fusion was tested on artificially paired samples because no public dataset records radio, radar and camera sensors watching the same scene at the same time. Each test scene in `results/fusion_eval.json` pairs independently sampled held-out test items from the three datasets, and the simulated flight in `results/scenario_summary.json` replays real held-out samples along a synthetic flight path. Allowing a single highly confident sensor (calibrated on validation data to at most 1% validation false alarms) to raise a single-sensor alert prevents silent outvoting when a drone is visible to only one sensor, while increasing combined false alarms on drone-free scenes and raising early outside-area alerts when radio detects a drone between 900 m and 1,200 m.

## Speed and memory on processor-only hardware

Inference latency (mean time and p95, the time below which 95% of calls completed) and peak physical RAM (measured per component in fresh Python processes via `dronebench --offline benchmark --out results/benchmark.json`) are stored in `results/benchmark.json` and detailed alongside hardware scaling profiles in `docs/HARDWARE.md`. These figures were measured on a 2-vCPU Intel Xeon 2.30 GHz Linux cloud machine with 7.8 GB RAM and no GPU, standing in for the reference Windows 10 laptop (Intel Core i7-8550U, 16 GB RAM, no NVIDIA GPU).

| Component | Input | Mean latency (ms) | p95 latency (ms) | Peak memory (MB) | Source file |
|---|---|---|---|---|---|
| Radio (`rf`) | One 2048-bin spectrum | 0.379 | 0.565 | 123.7 | `results/benchmark.json` |
| Radar (`radar`) | One 11x61 map | 0.209 | 0.308 | 123.2 | `results/benchmark.json` |
| Camera visible (`camera_visible`) | One 640x512 frame | 88.322 | 99.834 | 182.2 | `results/benchmark.json` |
| Camera infrared (`camera_infrared`) | One 320x256 frame | 21.577 | 23.914 | 150.0 | `results/benchmark.json` |
| Fusion (`fusion`) | One 3-sensor decision | 0.014 | 0.016 | 80.8 | `results/benchmark.json` |

## Honest limitations

- **Camera false alarms are high** - trained from random initialisation at reduced scale on a laptop-class processor without third-party pretrained weights, the camera detector triggers false alarms on 32.6% of bird frames, 27.7% of airplane frames, 51.2% of helicopter frames and 57.9% of empty sky frames (`results/camera_eval.json`). Visible-light distant drone recall drops to 38.1% (`results/camera_eval.json`), whereas infrared recall is 99.9%.
- **Radio drone-type naming is weak on unseen flight modes** - while the RF model distinguishes drone presence from background with 98.5% accuracy and a 1.6% background false-alarm rate, naming which of the three drone models is flying reaches 51.4% on held-out flight modes (`results/rf_eval.json`). The DJI Phantom has only one recording in DroneRF, so its validation and test segments share that recording.
- **Fusion is tested on artificially paired scenes** - real simultaneous radio, radar and camera recordings would expose correlated weather, clutter and occlusion errors that independent pairing hides.
- **Public datasets cover narrow conditions** - all training and evaluation data comes from three external public collections (Swedish airports for camera, one radar in Madrid, three 2.4 GHz drones in one RF lab setup). Full details and the original recordings still needed for operational use are documented in `docs/DATASHEET.md`.
- **No hardware transmission or safety certification** - the bench never transmits radio signals or controls physical hardware, and it is an experimental portfolio and learning bench with no safety certification.
