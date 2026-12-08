# OTP, Email and Phishing Classifier

A machine learning-based text classification project designed to identify potentially fraudulent OTP messages, suspicious emails, and phishing-related content using Natural Language Processing (NLP).

The project uses TF-IDF feature extraction and Logistic Regression to classify text and distinguish legitimate communications from potentially fraudulent messages. The classification model is integrated into a Streamlit application for interactive predictions.

## Project Overview

Phishing messages and fraudulent communications are increasingly common forms of digital fraud. This project explores how machine learning and NLP can help identify suspicious textual patterns and support safer digital communication.

The application processes user-provided text, extracts relevant features, and predicts whether the message is legitimate or potentially fraudulent.

## Key Features

- OTP scam message classification
- Fraudulent email detection
- Phishing-related text classification
- Text preprocessing and feature extraction using TF-IDF
- Logistic Regression classification
- Interactive Streamlit interface
- Reported classification accuracy of approximately 96%

*Note: The reported accuracy should be interpreted in the context of the dataset and evaluation methodology used.*

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF Vectorization
- Logistic Regression
- Streamlit
- Jupyter Notebook

## Repository Structure

```text
OTP-Email-Phishing-Classifier/
│
├── datasets/
│   ├── otp_scam_dataset.csv
│   ├── fraud_email.csv
│   └── dataset_phishing.csv
│
├── phishing_classifier.ipynb
├── README.md
└── requirements.txt
```

## Datasets

The project uses three datasets:

| Dataset | Purpose |
|---|---|
| `otp_scam_dataset.csv` | OTP-related scam message classification |
| `fraud_email.csv` | Fraudulent email identification |
| `dataset_phishing.csv` | Phishing-related classification |

Dataset sources and applicable licenses should be documented before redistribution. If a dataset cannot legally be redistributed, obtain it from its original source and place it in the `datasets/` directory locally.

## Machine Learning Workflow

1. **Data Collection:** Load the OTP scam, fraudulent email, and phishing datasets.
2. **Data Preprocessing:** Clean and prepare textual data for analysis.
3. **Feature Extraction:** Convert text into numerical representations using TF-IDF.
4. **Model Training:** Train a Logistic Regression classifier.
5. **Model Evaluation:** Evaluate classification performance using appropriate metrics.
6. **Deployment:** Provide an interactive interface through Streamlit.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/OTP-Email-Phishing-Classifier.git
cd OTP-Email-Phishing-Classifier
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Add the datasets

Ensure the three CSV files are available inside the `datasets/` directory.

### 4. Run the Jupyter Notebook

```bash
jupyter notebook phishing_classifier.ipynb
```

### 5. Run the Streamlit application

If your Streamlit application is saved as `app.py`, run:

```bash
streamlit run app.py
```

## Project Outcomes

- Developed an NLP-based text classification pipeline.
- Applied TF-IDF for text feature extraction.
- Implemented Logistic Regression for classification.
- Reported approximately 96% classification accuracy.
- Built an interactive Streamlit application for testing text inputs.

## Future Improvements

- Experiment with advanced models such as Naive Bayes, Random Forest, and transformer-based architectures.
- Improve generalization using larger and more diverse datasets.
- Evaluate precision, recall, F1-score, and confusion matrices.
- Explore real-time suspicious message detection.
- Investigate explainable AI techniques to understand classification decisions.

## Author

**Aditya Metkar**

Computer Science and Engineering Student  
Interested in Artificial Intelligence, Machine Learning, and Natural Language Processing.

## Disclaimer

This project is developed for educational and research purposes. Its predictions should not be treated as definitive proof that a message is safe or fraudulent. Avoid sharing sensitive personal information when testing the application.
