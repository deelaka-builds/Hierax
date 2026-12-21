# Hierax

Multi-sensor drone detection and classification across radio (RF), radar and camera inputs. Each sensor runs its own ONNX model on CPU, followed by a calibrated fusion step that combines whichever sensors are available.

**[Live demo](https://hierax.onrender.com)** (hosted on Render free tier; cold start takes ~50s after 15 min idle).

Experimental bench built on public datasets. Not certified for safety-critical use. Models are loaded strictly as ONNX (pickle files are rejected).

![Hierax web demo](assets/demo.png)

## Demo

- Run any of the 18 bundled held-out test samples (RF, radar, visible camera, infrared camera).
- Combine one sample per sensor to compare individual sensor scores against the fused output.
- Inspect a simulated flight replay across all three sensors.
- Upload an image, video (up to 20 s), RF spectrum (`.npz`) or radar map (`.npz` or CSV), up to 25 MB. Uploads are processed in memory and deleted immediately.

## Results

All datasets are split at the recording level so frames from the same clip never appear in both train and test (one DJI Phantom exception noted below). Full tables, sample sizes and 95% confidence intervals are in [docs/RESULTS.md](docs/RESULTS.md).

| Component | Held-out test result |
|---|---|
| Radio (RF) | ~98% drone-vs-background accuracy (~2% background false alarms); ~51% drone model classification |
| Radar | ~91% accuracy across 4 classes (car, drone, person, background noise) |
| Camera | ~92% recall on drone frames; high false-alarm rate on non-drone classes |
| 3-sensor fusion | ~96.5% accuracy on paired test scenes (~7% false alarms) |

RF alone scores slightly higher (~98%) than 3-sensor fusion on overall accuracy. Fusion matters when only one sensor sees the drone: single-sensor recall is ~95% for RF, ~59% for radar and ~52% for camera, and a single confident sensor can raise an alert even when the other two do not.

### CPU latency

Measured on a 2-vCPU cloud instance (no GPU):

| Component | Mean latency per input |
|---|---:|
| Radio (RF) | < 1 ms |
| Radar | < 1 ms |
| Camera visible (640 × 512) | ~90 ms |
| Camera infrared (320 × 256) | ~22 ms |
| Fusion | ~0.01 ms |

## Limitations

### Camera false alarms

Trained from scratch at reduced scale on CPU with no pretrained weights. False-alarm rates on non-drone test frames:

| Class | False-alarm rate |
|---|---:|
| Bird | ~33% |
| Airplane | ~28% |
| Helicopter | ~51% |
| Empty sky (n = 178) | ~58% |

Distant-drone recall in visible light is ~38%, compared to ~99.9% in infrared.

### RF model classification

RF presence detection is strong (~98%), but naming the specific drone model drops to ~51% on unseen flight modes. The DJI Phantom has only one recording in the dataset, so its validation and test segments come from the same flight.

### Paired fusion evaluation

No public dataset records RF, radar and camera simultaneously on the same scene, so fusion was evaluated by pairing held-out samples from the three separate datasets. Paired tests do not capture correlated real-world failures such as weather, clutter or occlusion.

### Dataset scope

Camera data comes from Swedish airports, radar data from a single site in Madrid, and RF data from three drones in one lab setup. Hierax operates strictly on recorded inputs and never transmits RF or controls hardware.

## License

The live demo and evaluation results are public here; source code is private for now. All rights reserved. See [LICENSE](LICENSE).

Third-party dataset attributions and licenses are in [NOTICE](NOTICE).
