# Tooth Numbering Detection (OralVis AI Research Intern Task)

This project implements **YOLOv8** for detecting and numbering teeth in panoramic dental X-rays using the **FDI system (32 classes)**.

## 📂 Dataset
- ~500 panoramic dental images
- YOLO-format annotations (FDI numbering system)
- Split: 80% Train, 10% Validation, 10% Test

## ⚙️ Training
The model was trained using Ultralytics YOLOv8 with the following configuration:

```bash
yolo detect train data=data.yaml model=yolov8s.pt imgsz=640 epochs=50 batch=16
```

- Input size: 640x640  
- Epochs: 50  
- Batch size: 16  
- Pretrained weights: yolov8s.pt  

## 📊 Results
| Metric     | Value   |
|------------|---------|
| Precision  | 87.5%   |
| Recall     | 90.1%   |
| mAP@50     | 91.3%   |
| mAP@50-95  | 60.1%   |

### Training Curves
The training curves (loss, precision, recall, mAP) are available in `results/results.png`.

### Confusion Matrix
Both absolute and normalized confusion matrices are available in `results/`.

### Sample Predictions
Sample annotated test images are available in `results/predictions/`.

![Sample Prediction](results/predictions/sample.jpg)

## 📦 Weights
The best trained weights are available in `weights/best.pt`.  
They can be used for inference as follows:

```bash
yolo detect predict model=weights/best.pt source=path/to/test/images
```

## 🛠 Requirements
Install dependencies from `requirements.txt`:

```bash
pip install -r requirements.txt
```

## ✅ Inference Example
```python
from ultralytics import YOLO

model = YOLO("weights/best.pt")
results = model.predict(source="test/images", conf=0.5, save=True)
```

## 📖 References
- [Ultralytics YOLOv8 Documentation](https://docs.ultralytics.com/)
- [FDI World Dental Federation – Tooth Numbering System](https://www.fdiworlddental.org/)
