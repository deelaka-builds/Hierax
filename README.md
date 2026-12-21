# Hierax

I built Hierax to see how well three different sensors could detect and identify drones, both individually and together. It uses radio recordings, radar maps and camera footage. Each has its own model, and a fusion step combines the results from whichever sensors are available.

The whole thing runs on a CPU. No GPU required.

**[Try the live demo](https://hierax.onrender.com)**

The demo runs on Render's free tier, so it can take a minute to load if nobody's used it in a while.

Hierax is an experimental project built using publicly available datasets. It hasn't been certified for any safety-critical use. All models are exported in ONNX format, and the loader rejects pickle files to avoid the risks associated with executable Python objects.

I'm keeping the source code private for now.

![Hierax three-sensor fusion demo](assets/demo-fusion.png)

## What's in the demo

- Try any of the 18 samples from the test sets, covering radio, radar, visible light and infrared.
- Pick one sample from each sensor and compare the individual predictions with the combined result.
- Watch a simulated drone enter and leave an area and see how each sensor responds throughout the flight.
- Upload an image, a video of up to 20 seconds, a radio spectrum (`.npz`) or a radar map (`.npz` or CSV). The file size limit is 25 MB. Files are processed in memory and discarded immediately afterward.

![Hierax simulated flight replay and results](assets/demo-replay.png)

## How well does it work?

I split the datasets by recording rather than by individual frames. That way, the models couldn't train on part of a clip and then get tested on another part of the same clip. There's one exception involving the DJI Phantom, which I've explained below.

The full results, including sample sizes and 95% confidence intervals, are in [docs/RESULTS.md](docs/RESULTS.md).

| Sensor | Test results |
|---|---|
| Radio | About 98% accuracy distinguishing drones from background, with roughly a 2% false alarm rate. Identifying the drone model was closer to 50%. |
| Radar | About 91% accuracy across four classes (cars, drones, people and background noise). |
| Camera | Detected drones in about 92% of frames containing one, although false alarms were a problem. |
| All three combined | Just over 96% accuracy on paired test scenes, with a false alarm rate of about 7%. |

Radio alone actually scored higher than all three sensors combined on overall accuracy.

Where things get more interesting is when only one sensor picks up the drone. In those tests, radio caught about 95% of drones, radar caught 59% and the camera caught 52%. The fusion step allows a single sensor to trigger an alert if it's confident enough, even when the other two disagree.

### Performance

I ran the benchmarks on a two-core cloud CPU without a GPU.

| Component | Processing time per input |
|---|---:|
| Radio | <1 ms |
| Radar | <1 ms |
| Visible-light camera (640 × 512) | ~90 ms |
| Infrared camera (320 × 256) | ~22 ms |
| Fusion | ~0.01 ms |

## Where it falls short

### The camera sees drones that aren't there

This is the biggest problem with the current version. I trained the camera detector from scratch on a laptop-class CPU, without pretrained weights, and kept the training run fairly small.

Here's how often it reported a drone when there wasn't one.

| What's actually in the frame | False alarm rate |
|---|---:|
| Bird | About 33% |
| Airplane | A little over 25% |
| Helicopter | About 50% |
| Empty sky | Over 50% |

There were only 178 empty-sky frames in the test set, so there's quite a bit of uncertainty around that last figure.

Distance also made a considerable difference. The visible-light camera picked up only about 38% of distant drones, while the infrared camera picked up nearly all of them.

### Identifying the drone is harder than detecting it

The radio model is fairly reliable at telling whether a drone is present. Ask it which drone, though, and it gets the answer right about half the time.

There's also a limitation with the DJI Phantom data. The dataset contains just one recording of it, so the validation and test samples come from the same flight. I couldn't test how well the model would recognize a Phantom on a different flight.

### The sensors haven't been tested together in the field

I couldn't find a public dataset with radio, radar and camera recordings of the same drone at the same time. To test sensor fusion, I paired samples from the three separate test sets.

That leaves an important question unanswered. How well would the combined system perform when all three sensors are observing the same scene under real conditions?

Weather, clutter and obstructions can affect several sensors at once. Pairing unrelated recordings doesn't capture those effects, so the fusion results should be read with that limitation in mind.

### The datasets cover a fairly narrow range of conditions

The camera footage comes from Swedish airports, the radar recordings from a single site in Madrid and the radio recordings from three drones tested in the same lab setup.

I'd need a much wider range of recordings to establish how well these results hold up elsewhere.

Hierax only processes recorded data. It doesn't transmit radio signals or control any hardware.

## License

All rights reserved. See [LICENSE](LICENSE).

Dataset credits and licenses are listed in [NOTICE](NOTICE).
