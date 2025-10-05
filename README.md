Project Title: Yeast Gene Expression Analysis

Author: Swara Sunil Patil
Roll Number: MM22B045

Problem Statement:
This project analyzes the Yeast gene expression dataset, which has 103 features and 14 functional category labels. The goal is to use t-SNE and Isomap to visually detect data veracity issues, such as noisy or ambiguous labels, outliers, and hard-to-learn samples. This helps understand the challenges a classifier would face.

Dataset:
The Yeast Dataset is obtained from the MULAN Repository, including the feature matrix X and the multi-label target matrix Y.

Tasks:

Preprocessing: Load the data, check dimensions, create a simplified target for visualization, and standardize the features.

t-SNE: Reduce the data to 2D using t-SNE, experiment with perplexities (5, 30, 50), visualize clusters, and identify noisy labels, outliers, and hard-to-learn regions.

Isomap: Reduce the data to 2D using Isomap, compare the results with t-SNE, and analyze global structure.

Visualizations:
2D scatter plots with points colored according to the simplified target categories.

Tools Used:
Python, Jupyter Notebook, scikit-learn, matplotlib.
