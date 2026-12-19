# Plastic Bottle Detection Using YOLOv8

## Project Overview

This project implements a computer vision-based plastic bottle detection system using YOLOv8.

The system identifies and localizes plastic bottles in images through object detection.

## Dataset

- Training images: 1,965
- Validation images: 188
- Testing images: 94
- Object classes: 1
- Class name: plastic-bottle

Polygon annotations were converted into YOLO bounding box format during dataset preparation.

## Model Configuration

- Model: YOLOv8n
- Training epochs: 30
- Number of classes: 1

## Independent Evaluation Results

| Metric | Result |
|---|---:|
| Precision | 98.23% |
| Recall | 97.52% |
| mAP50 | 98.23% |
| mAP50-95 | 92.60% |

## Real-World Testing

- Photographs tested: 10
- Total detections: 31
- Average image-level confidence: 88.19%

Additional experiments included:
- Confidence threshold comparison
- NMS IoU comparison
- Individual bottle detection experiments
- High-resolution testing

## Repository Structure

- notebook/ - Complete Google Colab notebook
- dataset/ - Prepared dataset
- weights/ - Official trained model
- results/ - Training and experimental results
- documentation/ - Project documentation
- code-snippets/ - Supporting code

## Installation

Install the required dependencies:

    pip install -r requirements.txt

## Running the Project

Open the notebook in Google Colab and follow the documented sections.

The prepared dataset and trained model weights must be available before running inference.

## Official Model

The trained model is available at:

    weights/best.pt

## Author

Richelle Ann Caina Calabroso

## Dataset Attribution

Dataset source: Roboflow Plastic Bottle Identifier.

License: CC BY 4.0.
