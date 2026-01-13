# Advanced Exploratory Data Analysis (EDA) on Gene Expression Data
## Project Overview

This project focuses on advanced exploratory data analysis (EDA) of high-dimensional gene expression data to uncover underlying patterns and sample-level variation.
Using dimensionality reduction techniques like Principal Component Analysis (PCA), the study visualizes how biological samples cluster based on their gene expression profiles.

The goal of this project is analytical insight, not biological discovery, making it suitable for data analytics.

## Dataset Information

Source: NCBI Gene Expression Omnibus (GEO)

Accession ID: GSE49712

Dataset Link:
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE49712

Data Type: RNA-Seq gene expression data

Format Used: FPKM normalized expression values

Note: Only processed expression data was used. No raw FASTQ or alignment steps were involved.

## Tools & Technologies

Python

Pandas & NumPy – data handling

Scikit-learn – PCA & preprocessing

Matplotlib & Seaborn – visualization

Jupyter Notebook

## Analysis Performed

Data cleaning and preprocessing

Log transformation and scaling

Principal Component Analysis (PCA)

2D visualization using PC1 and PC2

Group-wise comparison of sample clusters

Interpretation of variance captured by components

## Key Insights

PCA successfully reduced thousands of gene features into two principal components.

Samples from similar biological groups showed visible clustering.

Clear separation between groups indicates strong variance in expression profiles.




Disclaimer

This project is intended for analytical and educational purposes only and does not claim biological or medical conclusions.