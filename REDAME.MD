# Heart Abnormality Prediction from X-Ray Images

This project focuses on detecting **heart abnormalities from chest X-ray images** using deep learning.  
A large-scale dataset of approximately **70,000 heart X-rays** was used to train and evaluate the model.

The task is formulated as a **binary classification problem**:
- **Normal**
- **Abnormal**

---

## Dataset
- Size: ~70,000 X-ray images
- Modality: Chest / heart X-rays
- Labels: Normal, Abnormal

---

## Model Architecture

- **Base Model:** EfficientNet-B4 (pretrained on ImageNet)
- **Approach:** Transfer Learning + Fine-tuning
- **Output:** Binary classification (Normal vs Abnormal)

EfficientNet was chosen due to its strong performance on image classification tasks with optimal parameter efficiency.

---

## Training Strategies & Results

Two different fine-tuning strategies were explored to evaluate performance improvements.

### 1️⃣ Frozen Backbone (Feature Extraction)

- All EfficientNet-B4 base layers were frozen
- Only the custom classification head was trained

**Results:**
- **AUC:** 0.79  
- **Recall (Abnormal class):** 0.88  

This approach demonstrated strong sensitivity for abnormal cases but was limited by fixed pretrained features.

---

### 2️⃣ Fully Fine-Tuned Model

- All EfficientNet-B4 layers were unfrozen
- End-to-end training performed on the X-ray dataset

**Results:**
- **AUC:** 0.89  
- **Recall (Abnormal class):** 0.93  

Fine-tuning the entire network significantly improved model discrimination and abnormal case detection.

---

## Key Insights

- End-to-end fine-tuning improved **AUC by 0.10**
- Recall for abnormal cases improved from **0.88 → 0.93**
- Domain-specific feature learning is crucial for medical imaging tasks
- High recall was prioritized to minimize **false negatives**, which is critical in clinical screening

---

## Final Model

The **fully fine-tuned EfficientNet-B4** model was selected as the final model due to its superior performance and reliability in detecting abnormal cases.

---

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy, Pandas
- Matplotlib / Seaborn

---

## Author
**Ankit Kumar Dubey**
