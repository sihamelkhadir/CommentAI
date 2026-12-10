# CommentAI – French Sentiment Analysis

## Description

CommentAI is an Artificial Intelligence project designed to analyze and classify French-language comments according to their sentiment.

The system automatically identifies three sentiment categories:

- 😊 Positive
- 😞 Negative
- 😐 Neutral

This project explores Machine Learning techniques for Natural Language Processing (NLP).

## Objectives

- Collect and preprocess French comments.
- Clean and prepare textual data.
- Perform exploratory data analysis.
- Train Machine Learning models.
- Evaluate model performance.
- Predict the sentiment of new comments.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Natural Language Processing (NLP)
- Matplotlib
- Seaborn
- Jupyter Notebook

## Machine Learning Models

- Machine Learning classification model
- Linear Support Vector Machine (SVM)

## Results

The Linear SVM model achieved:

- Accuracy: 82.69%
- Macro F1-score: 82.41%

## Project Structure

```text
CommentAI/
├── data/
├── models/
├── notebooks/
├── src/
├── results/
├── requirements.txt
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/sihamelkhadir/CommentAI.git
```

Navigate to the project directory:

```bash
cd CommentAI
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the Project

Train the SVM model:

```bash
python -m src.train_svm
```

## Author

**Siham El Khadir**

Master's Student in Artificial Intelligence – ENSIAS

GitHub: https://github.com/sihamelkhadir


