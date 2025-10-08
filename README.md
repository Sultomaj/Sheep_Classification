# 🐑 Arabian Sheep Breed Classification Challenge


## 🏆 Overview

In celebration of **Eid al-Adha**, this competition invites participants to build a **machine learning model** capable of classifying **7 popular Arabian sheep breeds**—each deeply rooted in the region’s rich cultural heritage.

Sheep breeds such as **Naeimi**, **Najdi**, and **Harri** hold historical and traditional value across **Saudi Arabia** and neighboring regions.  
The goal is to develop an accurate **image classification model** that identifies each sheep breed from its image.

---

## 🧾 Dataset Description

The dataset includes labeled images of **7 local sheep breeds**, divided into training and test sets, accompanied by a CSV file containing class labels.


### 📄 CSV Details

| Column | Description |
|:--------|:-------------|
| **filename** | The name of the image file |
| **label** | The correct breed label (e.g., Naeimi, Najdi, Harri, etc.) |

---

## 🐏 Sheep Breeds Included

1. **Naeimi**  
2. **Najdi**  
3. **Harri**  
4. **Raei**  
5. **Sokoti**  
6. **Awassi**  
7. **Qatari**

*(Breeds may vary depending on dataset version.)*

---

## 🎯 Objective

Build a **robust deep learning model** that classifies each image into one of the seven sheep breeds using the provided dataset.  
The model should generalize well to the unseen test data.

---

## ⚙️ Rules and Guidelines

- **External Data:**  
  🚫 Using external datasets for training is strictly **prohibited**.  
- **Manual Labeling:**  
  🚫 Using **LLMs** or **vLLMs** to label test data is **not allowed**.  
- **Code Review:**  
  🧠 All submitted code will undergo a **review process** for compliance.  
- **Teams:**  
  👥 Maximum of **3 participants** per team.  
- **Eligibility:**  
  🌍 The competition is open globally, but **prizes** are limited to **Saudi residents**.

---

## 🧮 Evaluation Metric

The competition uses the **Macro-Averaged F1 Score** for evaluation.

The **F1 Score** combines **Precision** and **Recall**, making it ideal for imbalanced datasets:

\[
F1 = 2 \times \frac{Precision \times Recall}{Precision + Recall}
\]

Participants are ranked based on their **macro-averaged F1 score** on the test set.  
And my submission got a **94.2%** accuracy

---

## 🧠 Baseline Model (EfficientNet-B0)

A strong baseline was implemented using **EfficientNet-B0** with **5-Fold Cross Validation** and **Weighted Sampling** to handle class imbalance.



