# 🎓 European University Classification Using NLP and Machine Learning

![Python](https://img.shields.io/badge/Python-3.12+-blue.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-red.svg)
![NLP](https://img.shields.io/badge/NLP-TF--IDF-green.svg)
![Dataset](https://img.shields.io/badge/Dataset-ETER-success.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 📖 Overview

This project explores the classification of European universities based solely on their names using Natural Language Processing (NLP) and Machine Learning techniques.

The project uses data from the European Tertiary Education Register (ETER) and compares rule-based classification with machine learning approaches.

## 🎯 Objectives

* Clean and preprocess university names from ETER.
* Develop a rule-based classification system.
* Build a TF-IDF + Logistic Regression classifier.
* Analyze university naming conventions across Europe.
* Visualize category distributions and geographical trends.
* Create a reproducible NLP research workflow.

---

## 📊 Dataset

Source:

European Tertiary Education Register (ETER)

Dataset Characteristics:

* ~36,950 records
* 80 columns
* Multiple European countries
* University names in local and English formats

Relevant fields used:

```text
BAS.INSTNAME
BAS.INSTNAMEENGL
BAS.COUNTRY
BAS.FOUNDYEAR
```

---

## 🏷 Classification Categories

```text
religious_background

technical_or_field_specific

named_after_person_scientist

named_after_person_political

geographical_reference

institutional_form

historical_or_legacy

other
```

---

## 🏗 Repository Structure

```text
european-university-llm-classification/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_preparation.ipynb
│   ├── 02_rule_based_classifier.ipynb
│   ├── 03_tfidf_baseline_classifier.ipynb
│   ├── 04_prompt_engineering.ipynb
│   ├── 05_llm_classification.ipynb
│   ├── 06_model_evaluation.ipynb
│   └── 07_visualization_dashboard.ipynb
│
├── outputs/
│   ├── figures/
│   ├── models/
│   └── reports/
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🔬 Methodology

### 1. Data Preparation

* Load ETER dataset
* Extract English university names
* Remove duplicates
* Create cleaned dataset

### 2. Rule-Based Classification

Keyword-based categorization using:

* Technical
* Religious
* Institutional
* Geographic indicators

### 3. Feature Engineering

TF-IDF vectorization:

* Unigrams
* Bigrams
* Stop-word removal
* Vocabulary reduction

### 4. Machine Learning

Model:

```text
Logistic Regression
```

Features:

```text
University Name
```

Target:

```text
University Category
```

### 5. Evaluation

Metrics:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

---

## 📈 Generated Visualizations

The project automatically generates:

```text
category_distribution.png

top_countries.png

country_vs_category.png

foundation_year_distribution.png

category_share.png

confusion_matrix.png

pseudo_label_distribution.png

tfidf_confusion_matrix.png
```

All outputs are stored in:

```text
outputs/figures/
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/Subiswas36218/european-university-llm-classification.git

cd european-university-llm-classification
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate:

macOS/Linux

```bash
source venv/bin/activate
```

Windows

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

---

## 📊 Example Results

The analysis reveals:

* Strong prevalence of geographically named universities.
* Significant concentration of technical institutions in Central Europe.
* Distinct naming patterns across countries.
* Successful classification using NLP-based features.

---

## 🔮 Future Improvements

* Transformer-based classification
* BERT embeddings
* Zero-shot classification
* Named entity recognition
* University name semantic clustering
* Interactive Streamlit dashboard

---

## 👨‍💻 Author

Subhankar Biswas

M.Sc. Data Engineering
Constructor University

GitHub: https://github.com/Subiswas36218

LinkedIn: https://www.linkedin.com/in/subhankar-biswas-086830169/

---

## 📄 License

This project is licensed under the MIT License.
