Healthcare Analytics & AI-Based Prediction System
Complete Data Science Project | EDA | Machine Learning | Anomaly Detection | AI Recommendation
📌 Project Summary

This project performs an end-to-end analysis on a Healthcare Dataset.
It includes:

🧪 Exploratory Data Analysis (EDA)

🤖 Supervised Learning: Predicting Test Results

🧭 Unsupervised Learning: Billing Amount Anomaly Detection

🩺 AI Doctor Recommendation (LLM-Based)

Dataset Source:
🔗 https://www.kaggle.com/datasets/prasad22/healthcare-dataset

📂 Dataset Fields

Name

Age

Gender

Blood Type

Medical Condition

Date of Admission

Doctor

Hospital

Insurance Provider

Billing Amount

Room Number

Admission Type

Discharge Date

Medication

Test Results

🚀 Features & Tasks Completed
🧪 Task 1 — Exploratory Data Analysis
✔ Numerical Distributions

Age

Billing Amount

Room Number

✔ Categorical Frequency Analysis

Medical Condition

Admission Type

Medication

📈 Tools Used

pandas, matplotlib, seaborn

🤖 Task 2 — Supervised Learning (Predict Test Results)
✔ Steps Performed

Preprocessing with ColumnTransformer

Encoding categorical fields

Scaling numerical fields

Train/Test Split

Training a Random Forest Classifier

Evaluation using:

Accuracy Score

Classification Report

Predictions vs Actual

🧭 Task 3 — Unsupervised Learning (Anomaly Detection)
✔ Performed Using:

Z-Score

IQR (Interquartile Range)

✔ Output

Detect unusually high bills

Detect unusually low bills

Mark anomalies for review

🩺 Task 4 — AI Doctor Recommendation (LLM Based)

Using:

Predicted Test Result

Age

Medical Condition

Medication

The AI generates a short doctor-style recommendation.

🏥 Sample Output

AI Doctor Recommendation:
Based on your predicted test result Positive and your condition (Diabetes), it is recommended to follow a low-sugar diet, take medication regularly, stay hydrated, and schedule a follow-up consultation.

▶️ How to Run (Google Colab)
1️⃣ Install Kaggle
!pip install kaggle

2️⃣ Upload kaggle.json
from google.colab import files
files.upload()

3️⃣ Setup Kaggle Credentials
!mkdir ~/.kaggle
!mv kaggle.json ~/.kaggle/
!chmod 600 ~/.kaggle/kaggle.json

4️⃣ Download Dataset
!kaggle datasets download -d prasad22/healthcare-dataset
!unzip healthcare-dataset.zip

🛠 Tech Stack

Python

Pandas

NumPy

Scikit-Learn

Matplotlib

Seaborn

Google Colab

LLM (ChatGPT / OpenAI API — optional)

📌 Project Structure
📁 Healthcare-Project/
│── healthcare_analysis.ipynb
│── healthcare_dataset.csv
│── README.md
│── requirements.txt

⭐ Key Learning Outcomes

Performing real-world data EDA

Feature preprocessing and encoding

Building ML classification models

Detecting anomalies using statistics

Integrating Machine Learning + LLMs

End-to-end ML project workflow

🎯 Conclusion

This project demonstrates a complete ML pipeline including:

✔ EDA
✔ Supervised Learning
✔ Anomaly Detection
✔ AI Recommendation System


✔ Supervised Learning
✔ Anomaly Detection
✔ AI Recommendation System

It is a strong portfolio project showcasing practical data science and AI skills.
