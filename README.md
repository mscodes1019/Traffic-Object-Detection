# Traffic Object Detection with YOLO
## Project Overview

This project focuses on real-time traffic analysis using object detection models applied to images and video feeds. The main objectives are:

Optimizing traffic signal lights for smoother traffic flow

Assisting emergency vehicles to navigate congested roads

Traffic enforcement by detecting vehicles and pedestrians

By detecting objects such as cars, buses, motorcycles, bicycles, and pedestrians, the system enables automated analysis and intelligent traffic management.

## Dataset

The dataset consists of traffic images captured from Istanbul streets. Each image is annotated with bounding boxes in XML format. Key details:

Annotations: Provided per object in XML files, including class ID and normalized bounding box coordinates

Classes:

bicycle

bus

car

motorcycle

person

## Data Preparation:

Ensure each image has a corresponding annotation XML file

Convert XML annotations to YOLO-compatible text format

Organize data into YOLO directory structure with separate folders for train and validation datasets (80/20 split)

Images and labels are stored in:

data_yolo/
    images/train
    images/val
    labels/train
    labels/val

## Model Training

A pre-trained YOLOv8 Nano model is used as the base to reduce training time while maintaining good performance.

YOLOv8 Nano is 30% smaller than YOLOv8 Small but retains around 80% of its performance.

The model is fine-tuned on the traffic dataset for accurate detection of traffic objects.

Metadata for YOLO training includes class names, number of classes, and paths to train/validation datasets.

## Evaluation

The model's performance is evaluated using:

Precision-Recall Curves (PR curve)

F1 scores, confusion matrices

Visual inspection of predictions on validation images

Example results:

Detected objects in a single image:

cars: 6

motorcycles: 8

Detected objects across all test images:

cars: 47

motorcycles: 21

persons: 12

bicycles: 3

The evaluation confirms the model’s ability to accurately detect multiple objects in real-world traffic scenarios.

## Inference

YOLO is used to run detection on test images, drawing bounding boxes around detected objects.

Predictions include class ID, coordinates, and confidence scores.

The system is capable of real-time inference, making it suitable for live traffic feeds.

Results are saved in a structured format for further analysis.

## Tools & Libraries

Python: Core programming language

YOLO (Ultralytics): Object detection framework

Torch (PyTorch): Deep learning library

PIL / OpenCV: Image handling and visualization

tqdm: Progress tracking

YAML: Configuration files
