
# SMS Spam Detection Using Machine Learning

## Project Overview

SMS Spam Detection is a Machine Learning project that identifies whether a text message is Spam or Ham (Not Spam).

This project uses Natural Language Processing (NLP) techniques and the Multinomial Naive Bayes algorithm to classify SMS messages automatically.

The main objective is to detect unwanted spam messages and distinguish them from genuine messages using machine learning.

## Objectives

- Load and explore the SMS Spam Collection dataset.
- Understand the message and label columns.
- Convert text messages into numerical features using TF-IDF.
- Split the dataset into training and testing sets.
- Train a Multinomial Naive Bayes model.
- Predict whether messages are spam or ham.
- Evaluate model performance using accuracy, precision, recall and confusion matrix.

## Dataset

**Dataset Name:** SMS Spam Collection Dataset

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset

The dataset contains SMS messages classified into two categories:

- Spam: Unwanted or fraudulent promotional messages.
- Ham: Normal and genuine text messages.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TF-IDF Vectorization
- Multinomial Naive Bayes
- Visual Studio Code

## Machine Learning Workflow

1. Dataset Loading
2. Data Exploration
3. Data Cleaning
4. TF-IDF Feature Extraction
5. Train-Test Splitting
6. Naive Bayes Model Training
7. Spam/Ham Prediction
8. Model Evaluation

## Algorithm Used

### Multinomial Naive Bayes

Multinomial Naive Bayes is a supervised machine learning algorithm commonly used for text classification.

It predicts whether an SMS message belongs to the spam or ham category based on numerical text features generated using TF-IDF.

### TF-IDF Vectorization

TF-IDF (Term Frequency-Inverse Document Frequency) converts text messages into numerical representations that can be processed by machine learning algorithms.

## Project Structure

```text
SMS_Spam_Detection/
│
├── dataset/
│   └── spam.csv
│
├── spam_detection.py
│
├── requirements.txt
│
└── README.md
```

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone :https://github.com/srudhyasankaranarayanan/SMS-Spam-Detection-Using-Machine-Learning
```

### Step 2: Open the Project Folder

```bash
cd SMS_Spam_Detection
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Alternatively, install using requirements.txt:

```bash
pip install -r requirements.txt
```

### Step 4: Download the Dataset

Download the `spam.csv` file from Kaggle and place it inside the dataset folder.

### Step 5: Run the Project

```bash
python spam_detection.py
```

## Model Evaluation

The model is evaluated using the following performance metrics:

| Metric | Description |
|---|---|
| Accuracy | Overall correct predictions |
| Precision | Correct spam predictions among predicted spam messages |
| Recall | Actual spam messages correctly detected |
| Confusion Matrix | Shows correct and incorrect classifications |

The actual evaluation results are displayed when the Python program is executed.

## Sample Predictions

| SMS Message | Prediction |
|---|---|
| Congratulations! You won a free prize! | Spam |
| Hello, how are you? | Ham |
| Claim your free lottery reward now! | Spam |
| Are you coming to college today? | Ham |

These are illustrative sample predictions.

## Expected Output

After executing the project, the following outputs are generated:

- Dataset information and label distribution.
- Spam vs Ham visualization.
- TF-IDF feature representation.
- Trained Naive Bayes model.
- SMS spam and ham predictions.
- Accuracy, precision and recall scores.
- Confusion matrix visualization.

## Future Improvements

- Develop a simple web application for SMS classification.
- Improve model performance using other machine learning algorithms.
- Add real-time SMS classification.
- Build a user-friendly interface using Streamlit.
- Support multiple languages.

## Conclusion

This project demonstrates how Machine Learning and Natural Language Processing can be used to detect spam SMS messages.

By combining TF-IDF feature extraction with the Multinomial Naive Bayes algorithm, the system can classify messages into spam and ham categories.

The project provides practical knowledge of text preprocessing, feature extraction, model training, prediction and performance evaluation.

## Author
 
**Srudhya Sankaranarayanan**
