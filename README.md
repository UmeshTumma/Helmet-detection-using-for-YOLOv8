# Helmet Detection using YOLOv8

A real-time helmet detection system built using **Ultralytics YOLOv8**.

## Overview
This project detects whether a person is wearing a helmet using a YOLOv8 model. It works on images, videos, or live camera streams.

## Installation
```bash
pip install ultralytics opencv-python numpy
```

## Dataset Structure
```
data/
 ├─ train/images
 ├─ train/labels
 ├─ val/images
 └─ val/labels
```

YAML file example (`helmet.yaml`):
```yaml
path: ../data
train: train/images
val: val/images
names: ['helmet', 'no-helmet']
```

## Train Model
```bash
yolo detect train model=yolov8n.pt data=data_yaml/helmet.yaml epochs=50 imgsz=640
```

## Run Detection
```bash
yolo detect predict model=runs/detect/helmet_run/weights/best.pt source=0  # webcam
```

## Evaluate
```bash
yolo val model=runs/detect/helmet_run/weights/best.pt data=data_yaml/helmet.yaml
```

## Contact
Developed by **Umesh Tumma** — B.Tech (AI & DS), SCET Surat.
