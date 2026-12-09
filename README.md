# Classifying Dermatology Clinical Trial Interventions Using NLP

Kailee Segarra  
CMPS 6730 Natural Language Processing  
Tulane University

## Project Overview

This project explores the use of supervised natural language processing (NLP) to classify dermatology clinical trial summaries into five intervention categories: Drug, Biological, Device, Behavioral, and Procedure.

The project also examines the effects of class imbalance, overlapping clinical terminology, and explicit intervention-related keywords on classification performance.

### Research Questions

- How effectively can supervised NLP models classify dermatology clinical trial interventions using only study summaries?
- Can comparable classification performance be achieved after removing explicit intervention category names?
- Which intervention categories are most difficult to distinguish, and what linguistic or clinical factors may contribute to these classification errors?

## Dataset

Data were collected from [ClinicalTrials.gov](https://clinicaltrials.gov/) using its API. Searches were conducted across four dermatological conditions: acne, psoriasis, eczema, and melanoma.

A total of 9,095 unique clinical trial records were initially collected. Following filtering, category selection, and duplicate removal, the final dataset contains 3,970 clinical trial summaries.

| Intervention Category | Number of Studies | Percentage |
| --- | ---: | ---: |
| Drug | 2,947 | 74.23% |
| Biological | 536 | 13.50% |
| Device | 214 | 5.39% |
| Behavioral | 144 | 3.63% |
| Procedure | 129 | 3.25% |
| **Total** | **3,970** | **100%** |

![Final Class Distribution](figures/class_distribution.png)

The dataset was divided into stratified training, validation, and test sets using a 70/15/15 split with a random seed of 42.

## Methodology

Five classification approaches were implemented and evaluated:

- Majority-class baseline
- TF-IDF with Multinomial Naive Bayes
- TF-IDF with class-weighted Logistic Regression
- Masked TF-IDF with class-weighted Logistic Regression
- Word2Vec embeddings with class-weighted Logistic Regression

Additional analyses included:

- Feature importance analysis
- Keyword masking
- Confusion matrix analysis
- Category-specific performance evaluation
- Misclassification and error analysis

Due to substantial class imbalance, macro-F1 was selected as the primary evaluation metric.

![Experimental Methodology](figures/methodology_workflow_purple.png)

## Experimental Results

### Validation Performance

| Model | Validation Accuracy | Macro-F1 |
| --- | ---: | ---: |
| Majority-Class Baseline | 74.29% | 0.1705 |
| TF-IDF + Multinomial Naive Bayes | 77.65% | 0.2674 |
| TF-IDF + Logistic Regression | 77.98% | 0.6559 |
| **Masked TF-IDF + Logistic Regression** | **77.98%** | **0.6575** |
| Word2Vec + Logistic Regression | 67.56% | 0.5529 |

![Validation Model Comparison](figures/validation_model_comparison.png)

### Final Test Performance

Masked TF-IDF + Logistic Regression was selected for final evaluation based on its validation macro-F1 score.

| Metric | Result |
| --- | ---: |
| Test samples | 596 |
| Correctly classified | 467 |
| Incorrectly classified | 129 |
| Accuracy | 78.36% |
| Macro-F1 | 0.6545 |

![Final Test Confusion Matrix](figures/final_test_confusion_matrix.png)

## Key Findings

- Class-weighted Logistic Regression achieved substantially higher macro-F1 than Multinomial Naive Bayes.
- Removing explicit intervention category names resulted in comparable classification performance.
- TF-IDF outperformed averaged Word2Vec embeddings under the experimental configurations evaluated.
- Drug and Biological interventions demonstrated the greatest confusion due to overlapping clinical terminology.
- Behavioral interventions achieved relatively strong classification performance despite their limited representation in the dataset.
- Procedure interventions remained the most difficult category to classify based on F1-score.

## Interactive Classification Demo

An interactive classification interface was developed using Gradio to demonstrate a practical application of the selected model.

Users can enter a clinical trial summary and receive predicted probabilities across all five intervention categories.

The interface applies the same keyword masking and TF-IDF preprocessing procedures used during model training.

![Interactive Gradio Demo](figures/demo_screenshot.png)

The demo is intended as a research prototype rather than a validated clinical decision-making tool.

## Running the Project

The project was implemented in Python using Google Colab.

### Libraries and Technologies

- Python
- Pandas
- NumPy
- Requests
- Scikit-learn
- Matplotlib
- Gensim
- Gradio

### Instructions

1. Download or clone this repository.
2. Open `NLP_Project_Final.ipynb` in Google Colab.
3. Install the required dependencies using the installation cells provided in the notebook.
4. Run the notebook cells sequentially to perform data collection, preprocessing, model training, evaluation, and analysis.
5. Run the final Gradio interface cell to launch the interactive classification demo.
6. Enter a clinical trial summary or select an example to view the predicted intervention categories.

**Reproducibility Note:** The notebook retrieves clinical trial records from the live ClinicalTrials.gov API. Since the registry is continuously updated, future API requests may return different records. The dataset used for the reported experiments is included in this repository for reference and reproducibility.

## Project Resources

- [Final Project Report](report/Final_Project_Report.pdf)
- [Final Project Notebook](NLP_Project_Final.ipynb)
- [Final Dataset](data/dermatology_cleaned_dataset.csv)
- [Validation Model Results](results/validation_model_results.csv)
- [Final Test Results](results/final_test_results.csv)
- [Project Presentation](https://kaileesegarra.github.io/dermatology-nlp-classification/)
- [Milestone Report](report/Report_Project_Milestone.pdf)

## Limitations and Future Work

Potential extensions of this project include:

- Expanding the dataset to additional dermatological conditions.
- Increasing representation of minority intervention categories.
- Investigating alternative methods for addressing class imbalance.
- Evaluating pretrained biomedical language models, such as BioBERT and PubMedBERT.
- Extending the classification task to support multiple intervention categories.
- Improving model interpretability and probability calibration.

## Project Status

Complete — data collection, model development, experimental evaluation, feature importance analysis, error analysis, final report, presentation, and interactive classification demo completed.
