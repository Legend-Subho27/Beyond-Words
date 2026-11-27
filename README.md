# Beyond Words  
### CBSE Class X Artificial Intelligence Project

**An AI-powered English student-feedback sentiment analyser**

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28%2B-red)
![scikit-learn](https://img.shields.io/badge/scikit--learn-TF--IDF%20%2B%20Logistic%20Regression-orange)
![License](https://img.shields.io/badge/License-Educational-green)

---

## About the Project

**Beyond Words** is a Class X Artificial Intelligence practical project that demonstrates a complete text-classification pipeline:

1. Load a small synthetic dataset of student feedback  
2. Convert text into numerical features using **TF-IDF**  
3. Train a **Logistic Regression** classifier (Positive / Neutral / Negative)  
4. Evaluate the model with Accuracy, Precision, Recall, F1-score and Confusion Matrix  
5. Deploy an interactive web app using **Streamlit**

The application also provides simple **keyword-based emotion hints** and **topic suggestions**. These are rule-based and are **not** a trained emotion-recognition model.

> **Important**  
> The dataset is completely **synthetic / invented**. It does **not** come from any real student survey.  
> Do **not** use this prototype to grade, discipline, profile or diagnose people.

---

## Project Structure

```
Beyond-Words/
│
├── sentiment_app.py                    # Main Streamlit application
├── student_feedback_dataset.csv        # 60 synthetic feedback examples
├── Beyond_Words_CBSE_Class_X_AI_Project.docx  # Full project report
├── requirements.txt
├── README.md
└── .gitignore
```

---

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/Beyond-Words.git
cd Beyond-Words
```

### 2. (Recommended) Create a virtual environment
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit app
```bash
streamlit run sentiment_app.py
```

The app will open in your browser (usually at http://localhost:8501).

---

## Features of the Web App

| Tab | Description |
|-----|-------------|
| **Analyse feedback** | Enter any English comment → get predicted sentiment, confidence, emotion hint, detected topics and suggested next steps |
| **Dataset overview** | Class distribution chart + full table of the synthetic data |
| **Model evaluation** | Accuracy, Precision, Recall, F1-score, classification report and confusion matrix |
| **About & limitations** | How the system works + ethical guidelines |

---

## Model Details

- **Vectorizer**: `TfidfVectorizer` (unigrams + bigrams, English stop-words, max 3000 features)
- **Classifier**: `LogisticRegression`
- **Classes**: `positive`, `neutral`, `negative`
- **Train / Test split**: 75 % / 25 % (stratified)

### Typical Metrics (on the synthetic test set)

| Metric              | Value   |
|---------------------|---------|
| Accuracy            | ~40 %   |
| Macro Precision     | ~41 %   |
| Macro Recall        | ~40 %   |
| Macro F1-score      | ~40 %   |

> Note: Performance is modest because the dataset is very small (only 60 examples). This is intentional for classroom discussion about data size and model limitations.

---

## Dataset

- **File**: `student_feedback_dataset.csv`
- **Size**: 60 rows (20 Positive + 20 Neutral + 20 Negative)
- **Columns**: `text`, `sentiment`
- **Nature**: Completely invented for educational demonstration

---

## Project Report

A detailed CBSE-style project report is included:

**Beyond_Words_CBSE_Class_X_AI_Project.docx**

It contains:
- Certificate & Acknowledgement pages
- Introduction, Objectives, Methodology
- Dataset description
- Model training & evaluation (with actual metrics)
- Implementation details
- Limitations & Ethical considerations
- Conclusion, Future scope & Bibliography

Students should insert their own screenshots in Chapter 10.

---

## Ethical Guidelines

- Use only voluntary and preferably anonymous feedback  
- Remove personal names and identifying information  
- Always keep a human in the loop  
- Never use the predictions for grading, discipline or profiling  
- Clearly state that the training data is synthetic  

---

## Author

Class X Artificial Intelligence Student  
CBSE Curriculum  

---

## License

This project is intended for **educational use only**.  
You are free to use, modify and share it for learning purposes.
