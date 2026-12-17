YOLOv8 SMALL OBJECT DETECTION
Assignment 2 - AI-375 Computer Vision

PROJECT OVERVIEW
This project compares a pretrained YOLOv8s model with a fine-tuned YOLOv8s model for small object detection using the VisDrone dataset.

STUDENT
Name: Salman Mansoor
Student ID: F2023376383
Course: AI-375 Computer Vision

DATASET
Dataset: VisDrone
Training images: 6,471
Validation images: 548
Test-dev images: 1,610
The test-challenge split was not used because it does not provide ground-truth labels.

TRAINING CONFIGURATION
Model: YOLOv8s
Epochs: 30
Batch size: 16
Image size: 640
Optimizer: AdamW
Initial learning rate: 0.001
Random seed: 42

MODEL WEIGHTS
The model files are hosted on Google Drive because they are too large for a normal GitHub web upload.

Best model (best.pt):
https://drive.google.com/file/d/1v1VQ-yV7JNjVgY_IERVC24YYxYEI7a-i/view?usp=drive_link

Last checkpoint (last.pt):
https://drive.google.com/file/d/1dkPIk0GPhpsjp-klM1SmngfMQ9iRmaoJ/view?usp=drive_link

Make sure the Google Drive sharing permission is set to "Anyone with the link - Viewer" so the evaluator can access the files.

PROJECT CONTENTS
- Technical report: Word document in the main project folder
- README.txt: project information and model links
- Models: model weights are provided through the Google Drive links above
- Results: evaluation JSON files, comparison table, graphs, sample detections, confidence comparison, and training configuration
- Demo: demo_detected.mp4
- Source: Colab notebook (.ipynb) and its PDF copy

RESULTS
The project evaluates the baseline and fine-tuned models using Precision, Recall, mAP@0.5, mAP@0.5:0.95, inference time, and FPS. The report explains the class-mapping difference between the baseline and fine-tuned evaluations and discusses this as a limitation.

DEMO
A 20-second video-based detection demo is included in the Demo folder. It processes a pre-recorded video; it is not a live webcam demonstration.

HOW TO USE THE MODEL
Install Ultralytics:
pip install ultralytics

Download best.pt from the Google Drive link above, then run:
from ultralytics import YOLO
model = YOLO("best.pt")
results = model.predict(source="your_video.mp4", imgsz=640, conf=0.25, save=True)

REFERENCES
- Ultralytics YOLO documentation: https://docs.ultralytics.com/
- VisDrone dataset: https://github.com/VisDrone/VisDrone-Dataset
