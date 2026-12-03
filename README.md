# Measure Object Size with OpenCV

An interactive OpenCV tool that measures real-world lengths in a live camera feed.

Click two points on screen to measure the distance between them. After a one-time calibration against an object of known size, measurements are reported in centimetres instead of pixels.

![Measurement overlay](measurement.png)

## How it works

The tool converts pixel distances to physical units with a single scale factor derived during calibration: a known reference length is measured in pixels once, and every later measurement is divided by that ratio.

This is a **monocular, single-plane** method. It assumes the object being measured and the calibration reference lie in the same plane and at the same distance from the camera. Tilt or move the subject closer and the measurement drifts — for perspective-independent results you need a calibrated stereo pair or a depth sensor.

## Run

```bash
pip install opencv-python numpy
python main.py
```

The camera source is set at the top of `main.py`:

```python
url = "http://192.168.43.1:8080/video"   # IP Webcam app; use 0 for a local webcam
cap = cv2.VideoCapture(url)
```

## Controls

| Input | Action |
|---|---|
| Left click | Place a point (two points define a measurement) |
| `c` | Clear the points currently being placed |
| `r` | Clear all measurements |
| `k` | Enter calibration mode — measure a known length |
| `Enter` (in calibration mode) | Apply the current calibration |
| `+` / `-` | Adjust the reference length by 0.5 cm |
| `t` | Toggle between centimetres and pixels |
| `Esc` | Exit |

## Calibrating

1. Place an object of known length in the camera's plane — a ruler, a printed marker, a bank card.
2. Press `k`, then click its two endpoints.
3. Set the correct length with `+` / `-`, and press `Enter`.

The default is a 10 cm reference and a fallback ratio of 14 px/cm. **Measurements are meaningless until you calibrate** for your camera and distance.

## Files

```
main.py           the measurement tool
requirements.txt  OpenCV and NumPy
measurement.png   example of the on-screen overlay
```

## License

MIT — see [LICENSE](LICENSE).
