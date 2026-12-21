# Hierax

Hierax is a drone detection and classification bench. It takes radio recordings, radar maps and camera frames, runs each one through its own small model, and then a fusion step combines whichever sensors are available into one answer about whether a drone is there and what kind it is. Everything runs on a normal CPU with no GPU.

**[Try the live demo → https://hierax.onrender.com](https://hierax.onrender.com)**

*(Hosted on a free tier — if nobody has visited in the last 15 minutes, the first page load takes about 50 seconds to wake up.)*

This is a portfolio project built on public datasets. It's an experiment and it isn't certified for anything safety related. The models are exported as ONNX files and the loader refuses pickle files, so nothing runs code when a model is loaded. Source code is currently kept private.

![Hierax three-sensor fusion detection demo](assets/demo-fusion.png)

## What you can try in the live demo

- Click any of the 18 bundled held-out test samples across radio, radar, visible-light camera and infrared camera.
- Combine one sample per sensor into a fused three-sensor scene and see each sensor's probability and decision alongside the fused output.
- Inspect the simulated flight replay showing how radio, radar, camera and fusion respond second by second as a drone enters and leaves an area.
- Upload your own image, short video (up to 20 seconds), radio spectrum (`.npz`) or radar map (`.npz` or CSV), up to 25 MB. Uploads are processed in memory and deleted right after analysis.

![Hierax simulated flight replay and held-out results](assets/demo-replay.png)

## How well it works

Every number below was measured on held-out recordings the models never saw during training. Splits are by recording, so frames from one clip never end up on both sides. Full tables, 95% confidence intervals and sample sizes are in [docs/RESULTS.md](docs/RESULTS.md).

- **Radio (RF)** tells a drone from background about 98 percent of the time, with roughly 2 percent false alarms on background. Naming which drone it is does much worse, about half right.
- **Radar** gets about 91 percent right across four classes (car, drone, person and background noise).
- **Camera** finds a drone in about 92 percent of drone frames. Its false alarms are the weak spot, covered below.
- **Fusion** with all three sensors is right just over 96 percent of the time on paired test scenes, with about 7 percent false alarms on scenes with no drone. Radio on its own scores a little higher on accuracy, about 98 percent. Fusion earns its place when only one sensor sees the drone: radio alone still catches about 95 percent, radar about 59 and the camera about 52, and a single confident sensor can still raise the alert.
- **Speed on CPU** (2-core cloud CPU, no GPU): radio and radar models take under a millisecond per input, the camera takes about 90 ms for a 640 x 512 visible-light frame and about 22 ms for a 320 x 256 infrared frame, and the fusion step takes around a hundredth of a millisecond.

## What it gets wrong

The camera detector fires a lot when it shouldn't. It was trained from scratch at a small scale on a laptop-class CPU with no pretrained weights, and it raises a false alarm on about a third of bird frames, a bit over a quarter of airplane frames, half of helicopter frames and more than half of empty sky frames. The empty sky figure rests on only 178 frames, so its range is wide. A distant drone in visible light gets caught about 38 percent of the time, while infrared catches nearly all of them.

Radio can say a drone is there far better than it can say which one. The DJI Phantom has a single recording in the dataset, so its validation and test samples come from the same flight.

Fusion was tested on paired samples. No public dataset has radio, radar and camera watching the same scene at once, so held-out samples from the three datasets were paired up. Real scenes would bring correlated problems like weather, clutter and blocked views that pairing hides.

The data is narrow too: the camera data comes from Swedish airports, the radar data from one site in Madrid and the radio data from three drones in one lab setup. The bench never transmits radio and never controls any hardware.

## Licence

All rights reserved, see [LICENSE](LICENSE). Third-party dataset attributions and licences are in [NOTICE](NOTICE).
