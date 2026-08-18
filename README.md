## IR-DOC-RETRIEVAL-TASK-RA2411026050148-
A healthcare-focused Information Retrieval system developed using Python and Google Colab. It uses TF-IDF and cosine similarity to process user queries, calculate document relevance, rank healthcare documents, and retrieve the most relevant information from a custom healthcare dataset.

## Healthcare Information Retrieval using TF-IDF

## Overview

This project implements an Information Retrieval system for healthcare-related documents using the TF-IDF (Term Frequency-Inverse Document Frequency) technique.

The system accepts a user query and compares it with a collection of healthcare documents. TF-IDF is used to represent the documents and query as numerical vectors, while cosine similarity is used to determine the relevance of each document. The documents are then ranked according to their similarity scores.

## Objectives

- Preprocess healthcare-related textual data.
- Represent documents using TF-IDF.
- Process user queries using the same TF-IDF model.
- Calculate similarity between queries and documents.
- Rank documents based on their relevance.
- Retrieve the most relevant documents from the dataset.
- Evaluate the retrieval system.

## Dataset

A custom dataset containing 10 healthcare-related documents is used. Each document contains more than 100 words.

The dataset covers:

1. Remote Patient Monitoring
2. Medical Image Analysis
3. Diabetes Management
4. Hospital Information Systems
5. Telemedicine
6. Biomedical Sensors
7. Healthcare Data Security
8. Drug Discovery and Development
9. Mental Health Technology
10. Public Health Surveillance

## Methodology

The system follows these steps:

1. Load the healthcare document dataset.
2. Preprocess the document text.
3. Convert the documents into TF-IDF vectors.
4. Accept a query from the user.
5. Preprocess the query.
6. Convert the query into a TF-IDF vector.
7. Calculate cosine similarity between the query and each document.
8. Rank the documents according to their similarity scores.
9. Display the most relevant documents.

## TF-IDF

TF-IDF assigns a numerical weight to terms based on their importance within the document collection.

TF-IDF(t,d) = TF(t,d) × IDF(t)

Terms that occur frequently in a particular document but less frequently across the document collection receive higher weights.

## Document Ranking

Cosine similarity is used to compare the TF-IDF representation of the query with the TF-IDF representation of each document.

A higher cosine similarity score indicates greater similarity between the query and a document. The documents are therefore ranked in descending order of their similarity scores.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Output

The system accepts a healthcare-related query and returns the documents ranked according to their relevance.
## Project Files

```text
healthcare-information-retrieval-tfidf/
│
├── healthcare_ir_tfidf.ipynb
├── healthcare_ir_dataset_10_documents.csv
└── README.md
