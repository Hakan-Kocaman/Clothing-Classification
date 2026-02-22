# 🧥 Clothing Image Classification

This project focuses on multi-class clothing image classification using both classical machine learning and deep learning approaches.

## 📌 Classes

- Pants
- Shirt
- T-shirt

Each class contains approximately 200 images (balanced dataset).

---

## 🎯 Problem Type

Multi-class image classification problem.

- **Input:** Clothing image  
- **Output:** Predicted clothing category  

---

## 🧠 Approaches Used

Two different methodologies were implemented and compared:

### 1️⃣ HOG + Random Forest (Classical ML)

- Images converted to grayscale
- HOG (Histogram of Oriented Gradients) used for feature extraction
- Extracted features fed into Random Forest classifier

**Advantages:**
- Low computational cost
- Works well with small datasets
- Faster training

**Limitations:**
- Manual feature extraction
- Limited representation of complex patterns

---

### 2️⃣ MobileNetV2 + Data Augmentation (Deep Learning)

- Pretrained MobileNetV2 (ImageNet weights)
- Transfer learning applied
- Final layers modified for 3-class output
- Data augmentation used to improve generalization

**Advantages:**
- Automatic feature learning
- Higher classification performance
- Better generalization capability

**Limitations:**
- Higher computational cost
- Longer training time

---

## 📊 Dataset

- Manually collected clothing images from online sources
- 3 classes
- Balanced distribution (~200 images per class)
- Train/Validation/Test split:
  - 70% Train
  - 15% Validation
  - 15% Test
- Dataset split handled with `split.py`

---

## 📁 Project Structure

- `hog+rf.ipynb` → Classical ML pipeline
- `mobilenetV2.ipynb` → CNN-based transfer learning model
- `comparison.ipynb` → Performance comparison
- `presentation.ipynb` → Project explanation & analysis
- `split.py` → Dataset splitting script
- `rf_results.csv` → Random Forest results
- `cnn_results.csv` → CNN results

---

## ⚙️ Hyperparameters Considered

### HOG
- Orientations
- Pixels per cell
- Cells per block

### Random Forest
- n_estimators
- max_depth
- min_samples_split

### MobileNetV2
- Learning rate
- Batch size
- Number of frozen layers
- Data augmentation parameters

---

## 📈 Evaluation

Models were evaluated on:
- Accuracy
- Generalization capability
- Computational cost

Comparison results are available in:
- `rf_results.csv`
- `cnn_results.csv`

---

## 🚀 Technologies Used

- Python
- Scikit-learn
- OpenCV / skimage
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib

---
## 🧑‍💻 Author
Hakan Kocaman  
