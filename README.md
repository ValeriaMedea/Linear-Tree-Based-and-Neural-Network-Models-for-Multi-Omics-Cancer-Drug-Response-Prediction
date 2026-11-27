# IC50 Prediction 

Code supporting a manuscript in preparation.  
Pipeline for predicting IC50 values and performing binary classification.

## Notebooks
1. `Step 1. Preprocessing of IC50 dataset.ipynb` - Clean IC50 data 
2. `Step 2. Preprocessing mRNA expression data.ipynb` - Clean mRNA expression data and merge with the IC50 dataset
3. `Step 3. Preprocessing miRNA expression data.ipynb` - Clean miRNA expression data and merge with the IC50 dataset
3. `Step 4. Preprocessing mutation data.ipynb` - Process and normalise mutation data and merge with the IC50 dataset
5. 'Step 5. PCA on the gene expression data'- Perform PCA and k-means on the mRNA expression dataset and then plot the average IC50 among the different classes
6. 'Step 6. Train and test split' - Split the mRNA, miRNA and mutation datasets into train and test sets
7. 'Step 7. mRNA with PCA, on the whole dataset and LDA'. Test linear, tree, and neural models on mRNA data with/without PCA, then LDA classification on the mRNA dataset
8. 'Step 8. Different feature selection approaches'. Test feature selection methods before fitting linear, tree-based and neural models
9. 'Step 9. miRNA model'.  Test linear, tree, and neural models on the miRNA dataset
10. 'Step 10. Overlapping genes , network analysis and reactome analysis'. Find most predictive overlapping miRNA and mRNA, network analysis + Reactome enrichment
11. 'Step 11. Mutation model'. Test linear, tree, and neural models on the mutation dataset, perform MSigDB Hallmark enrichment analyses 
12. 'Step 12.Ensemble analysis'. Integrate predictions from 3 models using ensemble, calculate correlation and variance explained by each model


## Requirements
numpy, pandas, scikit-learn, openpyxl, matplotlib, seaborn, networkx, gseapy, statsmodels 

## How to use
Run the notebooks in order from Step 1 to Step 12.

## Citation
If you use this code, please cite: [To be added upon publication]