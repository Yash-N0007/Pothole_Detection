# Pothole Detection using YOLOv8

A lightweight deep-learning system to detect road potholes using **Ultralytics YOLOv8**, aimed at supporting smart-city infrastructure and road maintenance workflows.

## 🚀 Model Performance
- **Precision:** 0.756  
- **Recall:** 0.657  
- **mAP@50:** 0.747  
- **mAP@50–95:** 0.458  
- **F1 Score:** 0.70  
- **Inference Speed:** ~14 ms per image (Tesla T4)

## 🛠 Tech Stack
- Python, PyTorch  
- Ultralytics YOLOv8  
- OpenCV  
- Google Colab / Jupyter Notebook  

## 📦 Usage
Train:
```python
from ultralytics import YOLO
model = YOLO("yolov8n.pt")
model.train(data="dataset/data.yaml", epochs=50, imgsz=640)
