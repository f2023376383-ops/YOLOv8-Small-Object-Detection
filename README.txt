YOLOv8 SMALL OBJECT DETECTION Assignment 2 - AI-375 Computer Vision

Student: Salman Mansoor Student ID: F2023376383

1.  PROJECT OVERVIEW This project compares a pretrained YOLOv8s model
    with a fine-tuned YOLOv8s model for object detection on the VisDrone
    dataset. The main aim is to study how fine-tuning affects the
    detection of small objects in aerial images.

2.  DATASET Dataset: VisDrone Training images: 6,471 Validation images:
    548 Test-dev images: 1,610 Number of VisDrone classes: 10

The test-dev split was used for evaluation. The test-challenge split was
not used because it does not contain public labels.

3.  MODEL TRAINING Model: YOLOv8s Pretrained weights: yolov8s.pt Epochs:
    30 Batch size: 16 Image size: 640 x 640 Optimizer: AdamW Initial
    learning rate: 0.001 Seed: 42 Workers: 2

The model was trained on the training split and checked using the
validation split. The test-dev split was kept for final evaluation.

4.  MAIN RESULTS Baseline model (COCO-mapped classes): Precision: 0.2768
    Recall: 0.1376 mAP@0.5: 0.1086 mAP@0.5:0.95: 0.0591

Fine-tuned model (10 VisDrone classes): Precision: 0.4352 Recall: 0.3504
mAP@0.5: 0.3155 mAP@0.5:0.95: 0.1792

Fine-tuned model (8 classes, excluding tricycle classes): Precision:
0.4789 Recall: 0.3709 mAP@0.5: 0.3508 mAP@0.5:0.95: 0.2003

IMPORTANT: The baseline uses six COCO-mapped categories, while the
fine-tuned 8-class result uses eight VisDrone categories. Therefore,
these results do not represent a perfectly class-matched comparison.
Refer to the technical report for this limitation and the full
evaluation details.

5.  SPEED TEST A separate speed benchmark was performed on 200 test
    images after warm-up: Baseline: 106.77 FPS Fine-tuned: 83.68 FPS

The speed values above are from the separate benchmark. The video
demonstration was processed at approximately 2.36 FPS in the Colab
environment. It is a processed video demonstration, not a claim of
25-FPS live webcam performance.

6.  DEMONSTRATION The project includes a 20-second processed traffic
    video with YOLOv8 detection boxes, class labels, and confidence
    scores.

7.  PROJECT FILES

-   Technical report:
    YOLOv8_Small_Object_Detection_Technical_Report.docx
-   Source notebook: Source_Notebook.ipynb
-   Notebook PDF: Source_Notebook.pdf
-   Best trained model: best.pt
-   Last trained model: last.pt
-   Demo video: demo_detected.mp4
-   Evaluation results: all_results.json
-   Comparison table: comparison_table.csv
-   Performance graph: performance_comparison.png
-   Training loss curves: loss_curves.png
-   Sample detections: sample_detections.png
-   Confidence comparison: confidence_comparison.csv
-   Training configuration and plots: finetune_v8s/

8.  HOW TO USE THE MODEL Install the required package: pip install
    ultralytics

Load the trained model: from ultralytics import YOLO model =
YOLO(“best.pt”)

Run detection on an image: results = model.predict(source=“image.jpg”,
imgsz=640, conf=0.25, save=True)

Run detection on a video: results = model.predict(source=“video.mp4”,
imgsz=640, conf=0.25, save=True)

9.  REFERENCES

-   Ultralytics YOLO documentation: https://docs.ultralytics.com/
-   VisDrone dataset website:
    https://github.com/VisDrone/VisDrone-Dataset
-   VisDrone paper: https://arxiv.org/abs/1804.07437

10. NOTE The reported values are from this project’s evaluation outputs.
    Results may vary with hardware, software versions, and inference
    settings. See the technical report and notebook for methodology,
    detailed outputs, and discussion.
