# Classifying Dermatology Clinical Trial Interventions Using NLP

Kailee Segarra  
CMPS 6730 Natural Language Processing  

## Project Overview

This project explores the use of supervised natural language processing (NLP) to classify dermatology clinical trial summaries into five intervention categories: Drug, Biological, Device, Behavioral, and Procedure.

The project also examines the effects of class imbalance, overlapping clinical terminology, and explicit intervention-related keywords on classification performance.

## Dataset

Data were collected from ClinicalTrials.gov using its API. The cleaned dataset contains 3,961 clinical trial summaries across the five target intervention categories.

## Methods

- Majority-class baseline
- TF-IDF with Multinomial Naive Bayes
- TF-IDF with class-weighted Logistic Regression
- Evaluation using accuracy, macro-F1, and error analysis

## Preliminary Results

| Model | Validation Accuracy | Macro-F1 |
| --- | ---: | ---: |
| Majority-Class Baseline | 74.24% | 0.1704 |
| TF-IDF + Naive Bayes | 77.61% | 0.2674 |
| TF-IDF + Logistic Regression | 79.97% | 0.6534 |

## Project Resources

- [Project Notebook](NLP_Project_Milestone_Kailee.ipynb)
- [Milestone Report](report/Report_Project_Milestone.pdf)
- [Project Presentation](https://kaileesegarra.github.io/dermatology-nlp-classification/)

## Next Steps

- Analyze influential TF-IDF features
- Evaluate the impact of masking intervention-related keywords
- Compare performance with Word2Vec embeddings
- Evaluate the selected model on the held-out test set

## Project Status

In progress — preliminary experiments completed; final experiments and report forthcoming.
