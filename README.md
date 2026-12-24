# SafeHire AI – AI-Based Fake Job Detection System

SafeHire AI is a machine learning-based web application that helps users identify potentially fraudulent job postings using Natural Language Processing (NLP) and Machine Learning.

## About the Project

Online job scams are increasing, and fake job postings can mislead job seekers. SafeHire AI analyzes job descriptions and estimates whether a job posting is likely to be genuine or potentially fraudulent.

## Features

- Fake job detection using Machine Learning.
- Text analysis using TF-IDF Vectorization.
- Logistic Regression and Random Forest models.
- Fraud probability estimation.
- Suspicious keyword detection.
- Job analysis history.
- View and delete previous analysis records.
- User-friendly web interface.

## Technologies Used

- Python
- Machine Learning
- Natural Language Processing (NLP)
- Scikit-learn
- TF-IDF
- Logistic Regression
- Random Forest
- Flask
- HTML and CSS
- SQLite
- Google Colab

## Project Structure

```text
SafeHire-AI/
│
├── dataset/
│   └── README.md
│
├── models/
│   ├── fake_job_model.pkl
│   ├── tfidf_vectorizer.pkl
│   ├── random_forest_model.pkl
│   └── README.md
│
├── notebooks/
│   └── Fake_Job_Detection_Project.ipynb
│
├── reports/
│   ├── day4_eda_summary.txt
│   └── README.md
│
└── README.md
```

## Dataset

The project uses the Employment Scam Aegean Dataset (EMSCAD), available on Kaggle.

Dataset: [Fake Job Postings Prediction](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction)

The original dataset files are not included in this repository because of their large size. Download the dataset separately to reproduce the experiments.

## How It Works

1. User enters a job description.
2. The text is processed using TF-IDF.
3. Machine learning models analyze the description.
4. The system estimates the probability of fraud.
5. Suspicious indicators are displayed with the result.

## Project Objective

To develop an AI-based system that helps job seekers recognize suspicious job postings and make more informed decisions.

## Limitations

- Predictions are based on patterns learned from the training dataset.
- The dataset contains historical job postings and may not represent current scam patterns.
- Predictions are estimates, not proof that a job is genuine or fraudulent.
- Users should independently verify companies and never pay suspicious recruitment fees.

## Developed By

**Ritika Saxena**  
B.Tech – Computer Science and Engineering (AI & ML)

---

*SafeHire AI – Making Online Job Searching Safer with AI.*
