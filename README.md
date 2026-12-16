# AI Lie Detector (Experimental)

A realtime, in-browser demo that tracks eyes through a webcam or a video file and turns pupil size, blinks and gaze into a live "truth index". It is a single HTML file with no build step and no backend.

> **Entertainment only.** This is not a valid lie detector. Read [Shortcomings and limitations](#shortcomings-and-limitations) at the end of this file.

![App preview](assets/app-preview.png)

*The image is an illustration of the interface layout, not a real camera capture.*

## Features

- **Two sources:** live webcam, or a video file you choose or drag onto the player.
- **Start / Stop button** with a status pill (idle, loading, calibrating, live, stopped, finished).
- **Video playback with sound**, an on/off speaker button (inline SVG) and a volume slider. The camera mode stays muted to avoid echo.
- **Auto-zoom to face** so the face fills the player even in small or letterboxed clips. A magnifier button turns it on or off.
- **Fullscreen** button for the player.
- Realtime iris tracking with MediaPipe Face Mesh.
- Estimated pupil diameter for both eyes, in pixels and approximate millimetres.
- Gaze path, saccade count, last jump size and fixation time.
- Blink count and rate, lid openness and left/right eye sync.
- A 10-second personal calibration, then a live index with a LEANS TRUTH / UNCERTAIN / LEANS LIE verdict, a truth-to-lie gauge and scrolling charts.
- **End-of-video summary** with the average index and the share of time in each verdict.
- Dark UI with a verdict glow. Runs entirely in your browser, and video is never uploaded.

## Quick start

1. Download this folder.
2. Open `pupil-lie-detector.html` in a recent Chrome, Edge or Firefox. If the camera is blocked, serve it locally:
   ```bash
   python3 -m http.server 8000
   # then visit http://localhost:8000/pupil-lie-detector.html
   ```
3. Pick a source and click **START**:
   - **Live camera:** allow camera access and look at the camera in steady, even light.
   - **Video file:** choose or drop a video, then start. Use one front-facing, well-lit face.
4. Wait about 10 seconds while it calibrates, then watch the index.
5. Click **STOP**, or let the video end, to see the summary.

An internet connection is needed on first load, because the MediaPipe script and model files and the fonts come from a CDN.

## Controls

| Control | What it does |
| --- | --- |
| Live camera / Video file | Switches the source (stops any running analysis) |
| START / STOP | Starts or ends the analysis; each start resets the calibration |
| Choose video… | Opens a file picker (you can also drag a file onto the player) |
| Speaker button and slider | Turns sound on or off and sets the volume for video files |
| Magnifier | Turns auto-zoom to the face on or off |
| Corners icon | Toggles fullscreen |

## How it works

| Signal | How it is measured |
| --- | --- |
| Pupil size | Crop around each iris, find the dark region with a brightness threshold, scale by an assumed 11.7 mm iris diameter |
| Gaze | Iris position between the eye corners and lids |
| Saccades | Gaze velocity above a threshold, with a short refractory period |
| Blinks | Lid-opening ratio dropping below about 62% of its recent maximum |
| L/R sync | Disagreement between the two eyes' gaze positions |
| Index | Deviation from your own calibration baseline in pupil size, blink rate, saccade rate and gaze aversion, squashed to a 0 to 100 scale |

The verdict thresholds are below 55 for leans truth, 55 to 62 for uncertain and 62 or above for leans lie. The weights and thresholds are hand-picked, not learned from data. You can change them in the `onResults` function (look for the `S.idx=ema(...)` line).

## Project structure

```
pupil-lie-detector/
├── pupil-lie-detector.html   # the whole app (HTML + CSS + JS)
├── assets/
│   └── app-preview.png       # preview image used in this README
├── README.md
└── LICENSE
```

## License

This project is released into the **public domain** under [The Unlicense](LICENSE). You can copy, modify, publish, sell or use it for any purpose, commercial or not, with no restrictions and no attribution required.

Third-party pieces are not covered by this and keep their own licenses. MediaPipe is loaded from a CDN under Apache 2.0, and the Space Grotesk and JetBrains Mono fonts are under the SIL Open Font License.

## Shortcomings and limitations

- **It does not detect lies.** No eye signal has been shown to reliably separate lying from truth-telling, and even professional polygraphs are not accepted as scientifically valid by most researchers. Expect results close to chance.
- **The index is a guess.** The weights that combine pupil size, blinks and gaze are hand-picked. They were never trained or tested against recordings of verified lies and truths.
- **Honest people trigger it.** Pupils, blinks and gaze also change with nervousness, concentration, tiredness, surprise, caffeine, medication and plain curiosity. Liars can show no change at all.
- **Light dominates the signal.** Room and screen brightness change pupil size far more than emotion does. Lighting changes, camera auto-exposure and video compression or editing can move the reading more than a lie would.
- **Webcam pupil measurement is coarse.** A pupil is only a handful of pixels wide, so a one-pixel error is a large percentage change. The brightness-threshold method is also thrown off by glasses, reflections, dark brown irises and uneven lighting. Millimetre values are estimates based on an assumed average iris size.
- **Videos are harder than live use.** Compressed, cropped, cut or low-resolution clips lose eye detail, and a baseline taken from the first 10 seconds may not be a neutral moment. Auto-zoom changes only the display, not the analysis, so a small face in the frame still means fewer pixels per eye.
- **Tracking quality varies.** Head movement, low frame rate, partial face views, heavy makeup and eyelid shape can all degrade blink and gaze detection. Only one face is tracked.
- **Per-session calibration only.** The baseline comes from 10 seconds of the current session and is not reused.
- **No validation or accuracy figures.** There are no benchmarks, test data or error bars, so any accuracy claim would be unfounded.
- **Do not use it on real people.** It must not be used for hiring, security, legal, relationship or any other real decision. Using it to accuse or pressure someone would be harmful and unfair. Only analyse videos of people who agreed to it.
- **Needs a network and a modern browser.** It depends on CDN-hosted scripts and models, and it needs WebAssembly support, plus camera permission for live mode.
