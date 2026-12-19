# Applied_statistics: Statistical Analysis of Iris Dataset
## 1. Overview
This repository contains the assessment solutions to 26-27: 8651 -- APPLIED STATISTICS. The problems contained a structured analysis of the Iris Dataset.

## 2. About the dataset
The iris dataset was made famous by the paper The use of multiple measurements in taxonomic problems (Fisher,1936a) when it was used as an example of the classification method known as Linear Discriminant Analysis. Following Fisher’s initial use of the dataset, it has since become a common dataset used in machine learning. According to Unwin & Kleinman (2021) “Since then, it has been analysed using k-means clustering, hierarchical clustering, principal components, linear regression, logistic regression, random forests, naive Bayes classification, support vector machines, neural networks”.

The dataset contains three classes of Iris flowers: Iris versicolor, Iris setosa, and Iris virginica. Each class has 50 instances, resulting in 150 instances for the entire dataset. For each instance of iris flower, the following features are recorded: petal length, petal width, sepal width, and sepal length. **
![iris-machinelearning](https://github.com/user-attachments/assets/8f52e519-6d9e-4d01-b5c8-52ce704ff9fb)

## 3. Installation ⚙️

### Clone the repository:
```bash
git clone https://github.com/EmmaChubbCode/Applied_statistics.git
cd Applied_statistics
```
### Install dependencies:
```bash
pip install -r requirements.txt
```
### Run notebook
```bash
jupyter notebook problems.ipynb.
```
## Key Findings
The distribution of the overall data is not normal but bi-modal. Petal length and width were strongly correlated across the whole dataset (r=0.96) but more weakly within certain species, specially Setosa. ANOVA results suggest species differ significantly from one another in their mean petal lengths and mean petal widths, with the biggest differences between setosa and virginica.

## References
R. A. Fisher (1936a). "The use of multiple measurements in taxonomic problems". Annals of Eugenics. 7 (2): 179–188. doi:10.1111/j.1469-1809.1936.tb02137.x. hdl:2440/15227.

Other references and documentation are cited throughout the notebook.

