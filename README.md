
# Mice Protein Expression Classification

An AI Numerics data project by Vandana Vinod and Diya Jituri.
Course by Prof. Dr. Illia Horenko and Dr. Davide Bassetti.

## Dataset
Mice Protein Expression, UCI Machine Learning Repository
(Higuera, Gardiner and Cios), CC BY 4.0.
- 1080 measurements from 72 mice (15 per mouse)
- 77 protein expression features, with 1396 missing values
- 8 classes defined by genotype, behavior and treatment

## Method
- Exploratory analysis and correlation heatmap
- Visualization: PCA, t-SNE, Isomap, LLE, MDS, Spectral Embedding
- Feature selection: Random Forest and chi-square
- Preprocessing: mean imputation, min-max scaling, 90/10 split
- Genotype, treatment and behavior are not used as model inputs,
  because together they define the class

## Results
| Model               | Accuracy | Macro F1 |
|---------------------|----------|----------|
| K-Nearest Neighbors | 97.22%   | 0.973    |
| Logistic Regression | 97.22%   | 0.966    |
| Random Forest       | 100%     | 1.000    |

## Limitations
The split is by measurement, not by mouse, so measurements from the
same mouse can appear in both training and test sets. The scores are
likely optimistic for unseen mice.
