Sampling Techniques on Imbalanced Credit Card Dataset : 

1. Dataset
   
The credit card dataset used in this experiment is highly imbalanced, where fraudulent transactions form a very small portion of the data.
Dataset link: https://github.com/AnjulaMehto/Sampling_Assignment/blob/main/Creditcard_data.csv

2. Methodology
   
The dataset was first divided into training and testing sets using stratified sampling to preserve class distribution.
As required by the problem statement, class balancing was applied on the training data using random oversampling to address class imbalance.

After balancing, five probabilistic sampling techniques were applied:
i. Simple Random Sampling
ii. Systematic Sampling
iii. Stratified Sampling
iv. Cluster Sampling
v. Bootstrap Sampling

Five machine learning models were trained:
i. Logistic Regression
ii. Decision Tree
iii. Random Forest
iv. Naive Bayes
v. K-Nearest Neighbors

Models were evaluated using accuracy on an untouched test dataset.

3. Results

The results show that different sampling techniques significantly affect model accuracy. 
Advanced ensemble models such as Random Forest consistently performed better across most sampling methods.
Stratified and Bootstrap sampling produced more stable results compared to other techniques.

4. Discussion

Since the dataset is highly imbalanced, class balancing was a crucial step to ensure meaningful model learning. 
Probabilistic sampling techniques do not inherently balance class distributions, but they help in selecting representative subsets of data. 
The experiment demonstrates that the choice of sampling technique has a direct impact on model performance. 

5. Tools & Libraries
i. Python
ii. Pandas
iii. NumPy
iv. Scikit-learn
