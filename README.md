# Prodigy Internship — Data Science Projects

This repository showcases five independent tasks completed during the **Prodigy InfoTech Data Science Internship**.
Each task demonstrates a different real-world data science or machine learning problem — from data visualization and predictive modeling to sentiment analysis — implemented using **Python**, **Jupyter Notebooks**, and popular data analysis libraries.

---

## 🧭 Overview

Each folder (`Task-1` through `Task-5`) contains a self-contained notebook (`.ipynb`) and relevant datasets (`.csv` or `.xls`) used for analysis.
These tasks collectively explore:

* Exploratory data analysis and visualization
* Predictive modeling using [scikit-learn](https://scikit-learn.org/stable/)
* Data preprocessing and feature engineering with [pandas](https://pandas.pydata.org/)
* Statistical analysis and model evaluation
* Text preprocessing and sentiment classification using [NLTK](https://www.nltk.org/) or [TextBlob](https://textblob.readthedocs.io/)

---

## 🧩 Interesting Techniques

* **[Matplotlib](https://matplotlib.org/stable/)** and **[Seaborn](https://seaborn.pydata.org/)** for advanced data visualization, including pair plots, heatmaps, and trend analysis.
* Use of **[Pandas DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)** transformations (`groupby`, `pivot_table`, and `merge`) for structured data handling.
* Model training and evaluation using [scikit-learn pipelines](https://scikit-learn.org/stable/modules/compose.html#pipeline) for consistent preprocessing and prediction flow.
* Implementation of logistic regression and decision trees for binary classification tasks (e.g., predicting survival in the Titanic dataset).
* Sentiment analysis pipeline on textual data using tokenization and TF–IDF vectorization ([TfidfVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html)).
* Use of [NumPy broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html) for efficient matrix operations in preprocessing stages.

---

## 🧠 Notable Technologies

| Library / Technology                                                         | Purpose                                                |
| ---------------------------------------------------------------------------- | ------------------------------------------------------ |
| [Pandas](https://pandas.pydata.org/)                                         | Data manipulation and preprocessing                    |
| [NumPy](https://numpy.org/)                                                  | Numerical computations                                 |
| [Matplotlib](https://matplotlib.org/stable/)                                 | Data visualization                                     |
| [Seaborn](https://seaborn.pydata.org/)                                       | Statistical plotting                                   |
| [Scikit-learn](https://scikit-learn.org/stable/)                             | Machine learning models                                |
| [NLTK](https://www.nltk.org/) / [TextBlob](https://textblob.readthedocs.io/) | Natural language processing                            |
| [Jupyter Notebook](https://jupyter.org/)                                     | Interactive environment for analysis and visualization |

Fonts used in visualization (if applicable):

* [DejaVu Sans](https://dejavu-fonts.github.io/) — Matplotlib default plotting font.

---

## 📁 Project Structure

```
Prodigy Internship/
├── .git/                 # Local Git configuration
├── Task-1/               # Population data visualization and analysis
│   ├── Infotech Task 1.ipynb
│   └── populationworld.csv
├── Task-2/               # Titanic survival prediction model
│   ├── infotechtask2.ipynb
│   ├── train.csv
│   ├── test.csv
│   └── gender_submission.csv
├── Task-3/               # Bank marketing data classification
│   ├── INFOTECHTASK3.ipynb
│   └── bank-additional-full.xls
├── Task-4/               # Twitter sentiment analysis
│   ├── infotech task 4.ipynb
│   └── twitter_training.xls
├── Task-5/               # Customer churn or behavioral analysis (unsupervised)
│   └── infotech task-5.ipynb
```

**Interesting directories:**

* `Task-*`: Each task folder is an independent Jupyter Notebook project with its dataset and trained models.
* `.git/`: Contains version control metadata for tracking progress across the internship.

---
