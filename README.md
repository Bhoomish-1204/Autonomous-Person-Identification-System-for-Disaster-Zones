# 🚨 Autonomous Person Identification System for Disaster Zones

An intelligent computer vision system for detecting people in disaster-zone environments using **RGB and thermal imagery**. The system uses **YOLOv8s** for human detection and evaluates the performance of RGB and thermal detection separately as the foundation for a future **RGB–Thermal–Ultrasonic sensor fusion system**.

---

## 📌 Project Overview

During disasters such as floods and other emergency situations, identifying people can be difficult because of poor visibility, darkness, smoke, occlusion, and environmental conditions.

This project aims to develop an autonomous person-detection system that combines information from multiple sensors to improve human detection in challenging disaster environments.

The current implementation focuses on developing and evaluating independent **RGB and thermal human-detection pipelines using YOLOv8s**.

The planned final system will integrate:

* 📷 RGB Camera
* 🌡️ Thermal (LWIR) Camera
* 📡 Ultrasonic Sensor
* 🤖 YOLOv8-based Human Detection
* 🔗 Multi-sensor Data Fusion

---

## 🎯 Objectives

* Detect people in challenging disaster environments.
* Utilize both visible-spectrum RGB and thermal information.
* Convert VTUAV XML annotations into YOLO-compatible labels.
* Train independent YOLOv8s models for RGB and thermal imagery.
* Evaluate detection performance using standard object-detection metrics.
* Develop a foundation for RGB–Thermal–Ultrasonic sensor fusion.

---

## 🏗️ Current System Architecture

```text
                 Disaster Environment
                         │
             ┌───────────┴───────────┐
             │                       │
        RGB Camera              Thermal Camera
             │                       │
             ▼                       ▼
        YOLOv8s RGB            YOLOv8s Thermal
             │                       │
             ▼                       ▼
       Person Detection        Person Detection
             │                       │
             └───────────┬───────────┘
                         │
                  Future Fusion
                         │
                         ▼
              Ultrasonic Sensor
                         │
                         ▼
             Tri-Sensor Detection
```

> **Current status:** RGB and thermal detection branches have been implemented and evaluated. RGB–thermal–ultrasonic fusion is the next development stage.

---

## 🧠 Methodology

### 1. Dataset Preparation

The project uses the **VTUAV dataset** for RGB and thermal human detection.

The original annotations are provided in XML format.

The annotations are converted into YOLO format:

```text
XML Annotation
      ↓
Bounding Box Extraction
      ↓
Normalization
      ↓
YOLO TXT Annotation
```

Each detection contains:

```text
class_id x_center y_center width height
```

The current system uses a single detection class:

```text
0: person
```

---

### 2. RGB Dataset Preparation

The RGB images are organized into:

```text
VTUAV_RGB_YOLO/
├── images/
│   ├── train/
│   └── val/
│
└── labels/
    ├── train/
    └── val/
```

The dataset configuration contains one class:

```yaml
nc: 1

names:
  0: person
```

---

### 3. RGB Model Training

A pretrained **YOLOv8s** model is used for RGB human detection.

Training configuration includes:

* Model: YOLOv8s
* Image size: 960 × 960
* Batch size: 8
* Epochs: 50
* Optimizer: AdamW
* Initial learning rate: 0.001
* Cosine learning-rate scheduling
* Mosaic augmentation
* MixUp augmentation
* Copy-Paste augmentation
* Scaling
* Translation
* Horizontal flipping
* AMP training

---

### 4. Thermal Dataset Preparation

A thermal version of the VTUAV dataset is prepared for independent thermal human detection.

An 80/20 split is created for training and validation.

```text
VTUAV_Mini/
└── ir/
    ├── images/
    │   ├── train/
    │   └── val/
    │
    └── labels/
        ├── train/
        └── val/
```

---

### 5. Thermal Model Training

A separate pretrained **YOLOv8s** model is trained using thermal imagery.

Training configuration:

* Model: YOLOv8s
* Image size: 640 × 640
* Batch size: 16
* Epochs: 50
* Optimizer: AdamW
* GPU acceleration
* Early stopping/patience
* Pretrained weights

---

## 📊 Current Results

The models are evaluated using:

* Precision
* Recall
* mAP@50
* mAP@50–95

### RGB YOLOv8s

| Metric    |     Result |
| --------- | ---------: |
| Precision | **56.30%** |
| Recall    | **44.98%** |
| mAP@50    | **44.44%** |
| mAP@50–95 | **14.32%** |

### Thermal YOLOv8s

| Metric    |     Result |
| --------- | ---------: |
| Precision | **80.69%** |
| Recall    | **73.29%** |
| mAP@50    | **79.33%** |
| mAP@50–95 | **44.64%** |

### 🏆 Best Current Result

**Thermal YOLOv8s — 79.33% mAP@50**

The thermal model currently provides substantially stronger detection performance than the RGB model on the evaluated validation set.

> Note: These results represent the individual RGB and thermal detection branches. They are **not yet the final tri-sensor fusion results**.

---

## 📈 Model Evaluation

The project generates several evaluation outputs, including:

* Confusion Matrix
* Normalized Confusion Matrix
* Precision Curve
* Recall Curve
* F1 Score Curve
* Precision–Recall Curve
* Validation Batch Predictions
* Sample Detection Results

These outputs are used to analyze model performance and identify detection errors.

---

## 🔍 Sample Detection

The trained models are used to generate bounding-box predictions on validation images.

Example output:

```text
Input Image
     ↓
YOLOv8s
     ↓
Person Detection
     ↓
Bounding Box + Confidence Score
```

Prediction confidence can be controlled using the YOLO confidence threshold.

---

## 🛠️ Technologies Used

| Technology        | Purpose                     |
| ----------------- | --------------------------- |
| Python            | Development                 |
| YOLOv8s           | Human detection             |
| Ultralytics       | YOLO training and inference |
| OpenCV            | Image processing            |
| XML / ElementTree | Annotation processing       |
| NumPy             | Numerical processing        |
| Matplotlib        | Visualization               |
| PIL               | Image handling              |
| YAML              | Dataset configuration       |
| Kaggle GPU        | Model training              |

---

## 📂 Repository Structure

```text
Autonomous-Person-Identification-System-for-Disaster-Zones/
│
├── README.md
│
├── notebooks/
│   └── training_experiments.ipynb
│
├── scripts/
│   ├── xml_to_yolo.py
│   └── dataset_preparation.py
│
├── training/
│   ├── train_rgb.py
│   └── train_thermal.py
│
├── evaluation/
│   └── evaluate.py
│
├── results/
│   ├── rgb/
│   └── thermal/
│
├── data/
│   └── README.md
│
└── requirements.txt
```

---

## 🚧 Current Progress

### Completed

* [x] VTUAV dataset setup
* [x] XML annotation analysis
* [x] XML → YOLO annotation conversion
* [x] RGB dataset preparation
* [x] Thermal dataset preparation
* [x] RGB YOLOv8s training
* [x] Thermal YOLOv8s training
* [x] RGB model validation
* [x] Thermal model validation
* [x] Precision and Recall evaluation
* [x] mAP@50 evaluation
* [x] mAP@50–95 evaluation
* [x] Confusion matrix generation
* [x] Precision/Recall/F1 curve generation
* [x] Prediction visualization

### 🔄 In Progress

* [ ] RGB–Thermal data fusion
* [ ] RGB–Thermal combined detection
* [ ] Ultrasonic sensor integration
* [ ] Tri-sensor fusion
* [ ] Real-time inference
* [ ] Disaster/flood-specific testing

---

## 🔮 Future Work

The next stage of the project will focus on combining the three sensing modalities.

### RGB + Thermal Fusion

Combine complementary information from visible and thermal imagery to improve detection under:

* Low-light conditions
* Poor visibility
* Partial occlusion
* Difficult environmental conditions

### Ultrasonic Integration

Use ultrasonic sensing to obtain distance/proximity information and complement visual detection.

### Tri-Sensor Fusion

The final system will combine:

```text
RGB
 │
 ├──────┐
 │      │
Thermal │──→ Sensor Fusion → Final Person Detection
 │      │
Ultrasonic
```

The goal is to improve the robustness and reliability of person detection in disaster environments.

---

## 📊 Performance Metrics

The project uses standard object-detection metrics.

### Precision

Measures how many detected objects are actually correct.

### Recall

Measures how many actual people are successfully detected.

### mAP@50

Mean Average Precision at an IoU threshold of 0.50.

### mAP@50–95

Mean Average Precision calculated across IoU thresholds from 0.50 to 0.95.

For this project, **mAP@50 is used as the primary detection-performance indicator**.

---

## ⚠️ Dataset

This project uses the VTUAV dataset for RGB and thermal human detection.

The dataset is **not included in this repository** due to size and distribution considerations.

Please obtain the dataset from its official/source distribution and follow the applicable dataset license and usage conditions.

---

## 💻 Installation

Install the required Python packages:

```bash
pip install ultralytics opencv-python matplotlib pillow pyyaml tqdm lxml
```

---

## ▶️ Running the Project

### Convert XML annotations

```bash
python scripts/xml_to_yolo.py
```

### Train RGB model

```bash
python training/train_rgb.py
```

### Train Thermal model

```bash
python training/train_thermal.py
```

### Evaluate model

```bash
python evaluation/evaluate.py
```

---

## 📌 Project Status

**Current Stage: RGB + Thermal Human Detection**

The individual detection models have been successfully trained and evaluated. The current best result is **79.33% mAP@50 using the thermal YOLOv8s model**.

The complete **RGB–Thermal–Ultrasonic autonomous person-identification system** is under development.

---

## 👨‍💻 Author's

**Bhoomish S**
**Sudarshan Reddy B**

B.E./B.Tech
Amrita Vishwa Vidyapeetham, Chennai Campus

---

## ⭐ Acknowledgement

This project uses the YOLO object-detection framework and the VTUAV dataset for experimentation and model development.
