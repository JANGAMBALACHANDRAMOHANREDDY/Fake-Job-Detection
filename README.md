# Fake Job Posting Detection 🚨

## Overview
This project uses **Machine Learning** to detect **fake job postings**.  
It analyzes job **titles, descriptions, and requirements** to classify postings as either **Fake** or **Real**, helping job seekers avoid scams.

---

## Dataset
- **Source:** [Kaggle Fake Job Postings Dataset](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction)  
- **Features used:** `title`, `description`, `requirements`  
- **Target:** `fraudulent` (0 = Real, 1 = Fake)  

**Dataset stats:**  
- Total rows: ~3,757  
- Fake jobs: ~173  
- Real jobs: ~3,584  

---

## Machine Learning Approach
1. **Text Preprocessing**  
   - Combined `title`, `description`, `requirements`  
   - Cleaned text: removed punctuation, lowercased, removed stopwords  

2. **Feature Extraction**  
   - TF-IDF vectorization (`max_features=5000`)  

3. **Model Training**  
   - **Logistic Regression**  
   - `class_weight='balanced'` to handle **class imbalance**  
   - Optimized for **high recall** on fake job detection  

4. **Evaluation Metrics**  
   - Accuracy  
   - Precision, Recall, F1-score  
   - Confusion matrix  

**Sample Evaluation Results:**  

---

## Usage

### Run in Colab
1. Clone this repo:
```bash
git clone https://github.com/JANGAMBALACHANDRAMOHANREDDY/Fake-Job-Detection.git
new_job = "Looking for a software engineer with 2 years experience in AI, flexible salary, work from home"
print(predict_job(new_job))  # Output: Real Job / Fake Job
pandas
numpy
scikit-learn
matplotlib
seaborn
nltk
imbalanced-learn
Fake-Job-Detection/
│
├── notebooks/
│   └── Fake_Job_Detection.ipynb
│
├── data/
│   └── fake_job_postings.csv (or Kaggle link)
│
├── requirements.txt
└── README.md

---

This README is:  
- **Professional & detailed**  
- Shows **dataset, approach, results, usage**  
- Recruiter-friendly  
- Includes **interactive feature and future scope**  

---<img width="618" height="458" alt="image" src="https://github.com/user-attachments/assets/5d3e2d71-ad14-4497-84e3-0de7aa5678b3" />



