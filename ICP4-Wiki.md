# **Module-1: ICP4**

**Objective:**

To develop a data model for the given glass.csv dataset using machine learning algorithms like Naive Bayes, SVM Linear and SVM RBF.

# **Problem Statement /Given Tasks:**

1. Find the correlation between supervised (target column)and sex column for the use case in class. Do you think we should keep this feature?

2. Implementing Naïve Bayes method using scikit-learn library Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd Use cross validation to create training and testing part Evaluate the model on testing part

3. Implement linear SVM method using scikit library Use the same dataset above Which algorithm you got better accuracy? Can you justify why?

4. use the SVM with RBF kernel on the same dataset. How the result changed?

# **Configurations:**

* python interpreter

* pycharm

* download libraries numpy and beautifulsoup
 
# **Features:**

* Programming elements:Classification

### **Task 1:**

In Task 1 we have to provide the comparison for the train dataset that whether the supervised (target column) is required with the sex column. 

**CODE:**

`import pandas as pd`

`train_df = pd.read_csv('train.csv')`

`test_df = pd.read_csv('test.csv')`

`X_train= train_df.drop("Survived",axis=1)`

`Y_train= train_df["Survived"]`

`X_test= test_df.drop("PassengerId",axis=1).copy()`

`#print(train_df[train_df.isnull().any(axis=1)])`

`train_df['Sex'] = train_df['Sex'].map( {'female': 1, 'male': 0} ).astype(int)`

`#print(train_df['Sex'])`

`print(train_df['Survived'].corr(train_df['Sex']))`

### **Output screenshot:**

In train dataset we have survived column and correlates the sex column female :1 and male:0 , displays the collective value

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP4/Documentation/Comparison.PNG)


### **Task 2:**

* Naive Bayes : Using Naive Bayes, for the given glass.csv dataset, it is showing the accuracy for the trained data and the test (prediction) data. 

* Naive Bayes algorithm calculates the probability of each feature and multiple all the features with the corresponding target probability. 

**CODE:**

`import pandas as pd`

`import numpy as np`

`import random as rnd`

`from sklearn.naive_bayes import GaussianNB`

`from sklearn.model_selection import cross_val_score, GridSearchCV, train_test_split`

`#Assumed you have, X (predictor) and Y (target) for training data set and x_test(predictor) of test_dataset`

`# Create SVM classification object`

`model = GaussianNB()`

`# there is other distribution for multinomial classes like Bernoulli Naive Bayes, Refer link`

`# Train the model using the training sets and check score`

`X_train = pd.read_csv('./glass.csv')`

`train_df, test_df = train_test_split(X_train, test_size=0.5, random_state=0)`

`X_train = train_df.drop("Type",axis=1)`

`Y_train = train_df["Type"]`

`X_test = test_df.drop("Type",axis=1)`

`Y_test = test_df["Type"]`

`combine = [train_df, test_df]`

`model.fit(X_train, Y_train)`

`#Predict Output`

`predicted= model.predict(X_test)`

`#print("train dataset",X_train)`

`#print("test dataset",X_test)`

`#print("prediction",predicted)`

`acc_nb = round(model.score(X_train, Y_train) * 100, 2)`

`acc_nb1 = round(model.score(X_test, Y_test) * 100, 2)`

`print("Naive Bayes accuracy is:",acc_nb)`

`print("Naive Bayes accuracy is:",acc_nb1)`


### **Output:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP4/Documentation/NaiveBayes.PNG)

### **Task 3:**

Using SVM linear, for the same dataset we are showing the accuracy values for training and testing data

**CODE:**

`# Support Vector Machine  Classification Using Linear`

`# Importing the libraries`

`import numpy as np`

`import matplotlib.pyplot as plt`

`from sklearn.model_selection import train_test_split`

`from sklearn.svm import SVC`

`import pandas as pd`

`# Importing the dataset`

`dataset = pd.read_csv('glass.csv')`

`# looking at the values of the dataset`

`dataset.head()`

`# Spliting the dataset in independent and dependent variables`

`X = dataset.values  # taking features for prediction`

`#print(X)`

`Y = dataset['Type'].values`

`# Splitting the dataset into the Training set and Test set`

`X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.20)`

`# Fitting SVC Classification to the Training set with linear kernel`

`svc_linear = SVC(kernel='linear', C=1, gamma=0.1).fit(X_train, y_train)`

`# Accuracy of SVM Linear kernel on Training set`

`print('Accuracy of the SVM Linear Kernel Classification on training part is: ', svc_linear.score(X_train, y_train))`

`# Accuracy of SVM Linear Kernel on Test Set`

`print('Accuracy of the SVM Linear Kernel Classification on testing part is: ', svc_linear.score(X_test, y_test))`


### **Output:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP4/Documentation/SVM%20Linear.PNG)

### **Task 4:**

Using SVM RBF Kernel, for the same dataset we are showing the accuracy values for training and testing data

**CODE:**

`# Support Vector Machine  Classification Using RBF Kernel`

`# Importing the libraries`

`import numpy as np`

`import matplotlib.pyplot as plt`

`from sklearn.model_selection import train_test_split`

`from sklearn.svm import SVC`

`import pandas as pd`

`# Importing the dataset`

`dataset = pd.read_csv('glass.csv')`

`# looking at the values of the dataset`

`dataset.head()`

`# Spliting the dataset in independent and dependent variables`

`X = dataset.values  # taking features for prediction`

`#print(X)`

`Y = dataset['Type'].values`

`# Splitting the dataset into the Training set and Test set`

`X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.20)`

`# Fitting SVC Classification to the Training set with rbf  kernel`

`svc_rbf = SVC(kernel='rbf', C=1, gamma=0.1).fit(X_train, y_train)`

`# Accuracy of SVM RBF kernel on Training set`

`print('Accuracy of the SVM RBF Kernel Classification on training part is: ', svc_rbf.score(X_train, y_train))`

`# Accuracy of SVM RBF Kernel on Test Set`

`print('Accuracy of the SVM  RBF Kernel Classification on testing part is: ', svc_rbf.score(X_test, y_test))`

### **Output:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP4/Documentation/RBF.PNG)

## **Comparison:**

### **1. Why SVM is better than Naive Bayes?**

we can say SVM Linear is performing better than Naive Bayes theorem. Naive Bayes comes under generative models when it comes for classification. On the other hand, SVM is based on the discriminant function. According to my research, SVMs are more likely to perform better as they can handle nonlinearities in the data. Naive Bayes performs better when the features are of independent of each which often doesn't happen in reality. That's the reason SVM is performing better on glass dataset than Naive Bayes.

### **2. Why SVM RBF kernal is better than SVM Linear ?**

SVM Linear is likely to perform better for linear datasets. But in reality we cannot have all the datasets as linear. RBF is the better option to work with nonlinearity datasets and linearity dataset. For the given dataset, RBF kernel was showing better performance rather than SVM Linear.

## **Conclusion:**

SVM is performing better than the Naive Bayes algorithm.

## **References:**

[https://www.python-course.eu/naive_bayes_classifier_scikit.php](https://www.python-course.eu/naive_bayes_classifier_scikit.php)

[https://www.analyticsvidhya.com/blog/2017/09/common-machine-learning-algorithms/](https://www.analyticsvidhya.com/blog/2017/09/common-machine-learning-algorithms/)
