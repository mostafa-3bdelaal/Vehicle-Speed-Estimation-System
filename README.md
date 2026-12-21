# Vehicle Speed Estimation from Video

Detects vehicles in a traffic video, tracks them across frames, and estimates each one's speed from a perspective-corrected view of the road. The output is an annotated video with a box, a track trail and a speed label per vehicle.

**Output video:** [sample result (v1.0)](https://github.com/mostafa-3bdelaal/Vehicle-Speed-Estimation-System/releases/download/v1.0/output.mp4)

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Roboflow%20inference-00FFFF)
![Supervision](https://img.shields.io/badge/Supervision-tracking%20%2B%20annotators-7B68EE)
![OpenCV](https://img.shields.io/badge/OpenCV-perspective%20transform-5C3EE8?logo=opencv&logoColor=white)

## Pipeline

1. **Detect.** `yolov8x-640` through Roboflow's inference server, filtered at a confidence threshold (default 0.3).
2. **Track.** `sv.ByteTrack` assigns and keeps an ID per vehicle across frames.
3. **Zone filter.** A `sv.PolygonZone` over the road area drops detections outside the lanes being measured.
4. **Perspective correction.** `ViewTransformer` maps a four-point quadrilateral on the road (`SOURCE`) to a flat rectangle 25 x 250 units (`TARGET`) with `cv2.getPerspectiveTransform` and `cv2.perspectiveTransform`. Without this step a car far up the road moves a few pixels per frame and a car near the camera moves dozens, and speed would be nonsense.
5. **Speed.** Positions are kept per track ID in a `deque` of one second of frames; displacement over that second, converted from transformed units to metres, gives speed in km/h.
6. **Annotate.** Box, label with the speed, and a two-second trace per vehicle, written to the target video with `sv.VideoSink`.

## Why the perspective transform is the whole trick

A traffic camera compresses distance: 100 px near the horizon is tens of metres, 100 px at the bottom of the frame is two metres. The four `SOURCE` points are the corners of a known stretch of road; mapping them onto a fixed rectangle makes pixel distance proportional to real distance, so speed becomes a division instead of a guess.

`SOURCE` in the script is calibrated to the sample highway footage. For other footage, pick four points on your own road surface and set `TARGET_WIDTH` / `TARGET_HEIGHT` to the real width and length in metres.

## Run it

```bash
git clone https://github.com/mostafa-3bdelaal/Vehicle-Speed-Estimation-System.git
cd Vehicle-Speed-Estimation-System
pip install inference supervision opencv-python numpy
```

You need a Roboflow API key (free tier works) and a source video:

```bash
export ROBOFLOW_API_KEY=your_key        # or pass --roboflow_api_key
python Speed_Estimation.py \
  --source_video_path input.mp4 \
  --target_video_path output.mp4
```

Optional flags: `--model_id` (default `yolov8x-640`), `--confidence_threshold` (0.3), `--iou_threshold` (0.7).

`video_download.py` pulls the sample clip used for the demo output.

## Notes

- The script as committed had typos that stopped it from running at all (`getprespectiveTransform`, `fram_rate`, `thickess`, `maclen`, and `ROPOFLOW_API_KEY`). They are fixed, so a fresh clone runs.
- Speed is only as good as the calibration: a wrong `SOURCE` quadrilateral gives a consistent but wrong number for every vehicle.
- One camera, one direction. Multi-lane traffic in both directions needs a zone and a sign per lane.

## Author

Mostafa Ahmed, AI engineer.
