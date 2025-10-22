
# PCB Flaw Detection

Automated defect detection for printed circuit boards (PCBs) using computer vision & deep learning.

---

## 🚀 Project Overview  
This project implements a vision-based system for detecting flaws in PCBs (such as open circuits, shorts, missing components, spurs, etc.). The goal is to provide an end-to-end pipeline — from image acquisition / dataset preparation → preprocessing → model training → inference and evaluation.  
It is designed for industrial quality control, where speed, accuracy and reliability matter.

---

## 📋 Key Features  
- Data ingestion and preprocessing of PCB images (e.g., image resizing, augmentation)  
- Deep learning model for defect detection (object detection or classification depending on implementation)  
- Inference script for new images → outputs locations/types of defects  
- Evaluation of the model: metrics like mean Average Precision (mAP), F1-score, inference time  
- Modular codebase so you can experiment with different model architectures or datasets  
- (Optional) Visualization of detection results (bounding boxes on PCB images)  

---

## 🧩 Tech Stack  
- Language: Python 3.x  
- Deep learning framework: e.g., TensorFlow/Keras or PyTorch (adjust to your implementation)  
- Computer vision: OpenCV, PIL  
- Dataset: Images of PCBs with labeled defects (e.g., bounding boxes + class labels)  
- Model saving/loading: e.g., `.pt` or `.h5` format, joblib/pickle for ancillary parts  
- Tools & utilities: Jupyter Notebooks (for experimentation), scripts for production-ready inference  

---

## 🗂 Project Structure  
```

PCB-Flaw-Detection/
│
├── data/
│   ├── raw/               # original PCB images (with defects and non-defective)
│   └── processed/         # pre-processed images, annotations ready for model
│
├── notebooks/             # Jupyter Notebooks for exploration/training
│   └── explorations.ipynb
│
├── src/                   # core code
│   ├── preprocess.py      # image loading, augmentation, annotation parsing
│   ├── train_model.py     # training the defect detection model
│   ├── inference.py       # run model on new PCB images & output defect locations/types
│   ├── evaluate.py        # evaluate model performance on test set
│   └── utils.py           # helper functions (plotting, metrics, etc.)
│
├── models/                # saved model weights/checkpoints
│   └── best_model.pth
│
├── outputs/               # results: predictions, evaluation reports, plots
│   ├── predictions/
│   └── metrics_report.pdf
│
├── requirements.txt       # Python dependencies
└── README.md              # this file

````
*(Adjust folder/file names to match your actual repo structure.)*

---

## ✅ Getting Started  
### Prerequisites  
- Python 3.x  
- GPU (recommended for training), though CPU may work for inference/testing  
- Install dependencies:  
  ```bash
  pip install -r requirements.txt
````

### Running the Project

1. Clone the repo:

   ```bash
   git clone https://github.com/yasinarafathemon/PCB-Flaw-Detection.git
   cd PCB-Flaw-Detection
   ```
2. Prepare the data:

   * Place raw PCB images and annotation files in `data/raw/` (or adjust path in `preprocess.py`).
   * Run preprocessing:

     ```bash
     python src/preprocess.py
     ```
3. Train the model:

   ```bash
   python src/train_model.py \
     --data_path data/processed/ \
     --epochs 50 \
     --batch_size 16
   ```
4. Evaluate the model:

   ```bash
   python src/evaluate.py \
     --model_path models/best_model.pth \
     --test_data data/processed/test/
   ```
5. Make predictions on new images:

   ```bash
   python src/inference.py \
     --model_path models/best_model.pth \
     --image_path new_pcb_image.jpg \
     --output_path outputs/predictions/
   ```

---

## 🧪 Usage / Workflow

* Start by exploring the data: look at PCB images, defect classes, distribution of defect types.
* Preprocess the data: resizing, normalization, augmentation (rotate, flip, brightness variation) to increase robustness.
* Train the defect detection model. If using object detection (e.g., YOLO, Faster R-CNN): ensure annotation format is correct.
* After training, evaluate model on unseen test set: compute mAP, F1-score, precision/recall per defect class.
* Use inference to detect defects in new PCB images; output bounding boxes and labels for further inspection or automation.

---

## 📊 Metrics & Evaluation

Important metrics for PCB defect detection include:

* **mAP (mean Average Precision)** — how accurately the model localizes and classifies defects.
* **F1-score / Precision / Recall** — especially for harder defect types (small defects, dense clusters).
* **Inference Speed (FPS / ms per image)** — for industrial or real-time usage.
* **False Positive Rate / False Negative Rate** — minimizing missed defects or false alarms is critical in manufacturing.

---

## 🔮 Future Enhancements

* Use more advanced object detection architectures (e.g., YOLOv8, FasterNet, Transformer-based models) for improved accuracy and speed.
* Build a lightweight model for edge deployment (in manufacturing lines).
* Incorporate explainability (e.g., Grad-CAM) so operators understand why the model flagged a defect.
* Deploy the system as a web app or API for direct integration into inspection pipelines.
* Collect more diverse PCB datasets, include more defect types and unseen layouts to boost generalization.

---

## 📄 License

This project is open source under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Yasin Arafat Emon**
GitHub: [yasinarafathemon](https://github.com/yasinarafathemon)
Feel free to reach out with questions, suggestions or collaboration enquiries!
