# AI 375 – Computer Vision Assignment 2
## Small Object Detection with YOLOv8

This repository contains the implementation and demonstration for comparing a pretrained YOLOv8n model with a model fine-tuned on VisDrone2019-DET.

### Project contents
- `small_object_detection_yolov8.ipynb` – complete notebook and outputs
- `best.pt` – fine-tuned model weights
- `yolov8n.pt` – pretrained baseline weights
- `realtime_demo.py` – live camera detection and recording script
- `training/` – training configuration and logs
- `results/` – evaluation tables, graphs, and detection outputs
- `requirements.txt` – dependencies
- `demo_video.mp4` – recorded real-time detection demo

### Dataset
VisDrone2019-DET: https://github.com/VisDrone/VisDrone-Dataset

The documented experiment used 1,000 training images, 200 validation images, and all 1,610 test-dev images. Evaluation compared six shared classes: person, bicycle, car, truck, bus, and motorcycle.

### Evaluation results

| Model | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 | FPS |
|---|---:|---:|---:|---:|---:|
| Baseline | 0.203 | 0.067 | 0.053 | 0.030 | 17.0 |
| Fine-tuned | 0.306 | 0.214 | 0.186 | 0.106 | 17.4 |

### Setup and run
Use Python 3.13 as documented in the project README. From the repository directory:

```bash
python -m venv venv
```

Windows CMD:
```cmd
venv\Scripts\activate
pip install -r requirements.txt
python realtime_demo.py
```

Press `q` in the camera window to stop early. The script's default camera source is 0 and the documented default recording duration is 18 seconds. Actual recording duration can vary depending on how the demo is stopped and the script implementation.

### Notes
The model was trained on elevated/aerial-style views. It is not intended for close-up face detection or close-range people detection. Test-set metrics and the live webcam demo are separate results.

See `AI375_Assignment2_Project_Report.docx` for the project report.
