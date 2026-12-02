\# Week 12 Class 3 — Wine Investigation



\## Analytical question



How do selected chemical measurements differ across the three wine classes, and how do relationships between selected measurements vary when the wines are examined by class?



This investigation focuses on alcohol, proline, total phenols, flavanoids, colour intensity and hue.



\## Data source, version and licence



\- \*\*Dataset:\*\* Wine Recognition Dataset.



\- \*\*Source:\*\* UCI Machine Learning Repository, distributed through sklearn.datasets.load\\\_wine.



\- \*\*Dataset size:\*\* 178 wine samples, 13 chemical measurements and 3 classes.



\- \*\*Scikit-learn version:\*\* Record the installed version using python -c "import sklearn; print(sklearn.\\\_\\\_version\\\_\\\_)".



\- \*\*Licence:\*\* Check the dataset-specific licence on the UCI repository before redistributing the data. The scikit-learn software licence should not automatically be treated as the dataset licence.



\- \*\*Dataset documentation:\*\* https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load\\\_wine.html



\## Steps to reproduce



1\. Clone or download this repository.



2\. Open a terminal in this folder.



3\. Install the required packages:



&#x20;  python -m pip install -r requirements.txt



4\. Start Jupyter Notebook:



&#x20;  jupyter notebook



5\. Open Class3\\\_Multivariate\\\_Lab.ipynb.



6\. Run all notebook cells in order.



The dataset is loaded through scikit-learn, so a separate dataset CSV file is not required.



\## Evidence-backed findings



1\. \*\*Proline levels differed across the three classes.\*\* Class 0 had the highest mean proline measurement at 1115.71, compared with 519.51 for Class 1 and 629.90 for Class 2.



2\. \*\*Flavanoid measurements also differed across classes.\*\* Class 0 had the highest mean at 2.98, followed by Class 1 at 2.08. Class 2 had the lowest mean at 0.78.



3\. \*\*The relationship between alcohol and proline varied across classes.\*\* The correlation was 0.361 for Class 0, 0.043 for Class 1 and -0.089 for Class 2. This suggests that the relationship was not consistent across the three groups.



\## Limitations and alternative explanations



1\. \*\*Correlation does not establish causation.\*\* The analysis identifies associations between chemical measurements but cannot prove that one measurement causes a difference between wine classes.



2\. \*\*Relationships differ across wine classes.\*\* The alcohol-proline correlations vary across the three groups. Therefore, an overall relationship may not represent the pattern within each class. These subgroup results are exploratory and require further statistical testing before drawing stronger conclusions.



\## AWS scenario reflection



\[Complete this section using the AWS scenario and reflection questions provided in the lab guide.]



\## GitHub Pull Request URL



\[Add the URL of your completed Class 3 Pull Request here.]
