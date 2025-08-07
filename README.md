
# Depression Severity Classification

This project focuses on detecting and classifying the **severity of depression** from toxic or harmful user comments using a multi-label classification approach.

---

# Objective

- Predict multiple depression severity labels from text.
- Perform **multi-label classification** on user comments.
- Labels include:
  - Psychotic Depression
  - Severe Depression
  - Moderate Depression
  - Mild Depression
  - Toxic Depression
  - Major Depression

---

# Dataset

- Source: [Kaggle Depression Multi-label Dataset](https://www.kaggle.com/)
- ~159,000 labeled toxic comments
- Each comment can have multiple depression-related labels

---

# Tools & Libraries

- Python
- TensorFlow / Keras
- Scikit-learn
- Matplotlib & Seaborn
- Google Colab

---

# 📈 Models Used

1. **TF-IDF + Logistic Regression** (Baseline)
2. **Keras BiLSTM Neural Network**

---

# Results

- F1 score comparison between Logistic Regression and BiLSTM:

  ![F1 Score Comparison](f1_comparison.png)

- Sample distribution of depression severity labels:

  ![Label Distribution](label_distribution.png)

---

# Key Insights

- **Logistic Regression** handled rare classes better.
- **BiLSTM** achieved higher overall accuracy.
- Deep learning models require balancing techniques (e.g., class weights, dropout).
- Moderate depression was harder to classify due to label imbalance.

---

# Next Steps

- Add regularization and dropout to prevent overfitting.
- Fine-tune a transformer model (e.g., DistilBERT).
- Explore data augmentation or SMOTE to improve minority class recall.

---

## 📎 Author

- [Your Name]
- Built on [Google Colab](https://colab.research.google.com/)
