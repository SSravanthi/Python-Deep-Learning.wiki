# **Module-1: ICP5**

**Objective:**

The main goal is find the regression model for the given datasets using machine learning algorithms - Linear Regression model and Multiple Regression Model.

# **Problem Statement /Given Tasks:**

1.Delete all the outlierdata for the GarageArea field (for the same data set in the use case: House Prices).

* for this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies.

2. Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.

Evaluate the model using RMSE and R2 score.https://umkc.box.com/s/ohp4ys6b1gv1qa8wxh7infnzw13vjeso

**You need to delete the null values in the data set

**You need to find the top 3 most correlated features to the target label(quality)


# **Configurations:**

* python interpreter

* pycharm

* download libraries numpy, pandas, scikit, matplotlib
 
# **Features:**

* Programming elements:Linear Regression and data analysis

### **Task 1:**

This is to delete the outlier elements and find the linear model for garaga area and sales price.
Salesprice is the dependant varaiable and garage area is the exploratory (independent variable).
we are displaying the graph as scatterplot for both considering zscore, since it is linear zscore will eliminates the error values beyond the range 3.

**CODE:**

`import pandas as pd`

`import matplotlib.pyplot as plt`

`from scipy import stats`

`import warnings`

`warnings.filterwarnings('ignore')`

`df_train = pd.read_csv('train.csv')`

`data = pd.concat([df_train['SalePrice'], df_train['GarageArea']], axis=1)`

`print(data)`

`data.plot.scatter(x='GarageArea', y='SalePrice');`

`error = stats.zscore(data)`

`#print(stats.zscore(data))`

`data1 = data[(error < 3).all(axis=1)]`

`#print((error < 3).all(axis=1))`

`data1.plot.scatter(x='GarageArea', y='SalePrice');`

`plt.show()`

### **Output screenshot:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP5/Documentation/task1-figure1.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP5/Documentation/task1-figure2.PNG)


### **Task 2:**

* In this task, for winequality-red dataset we are finding the top three correlation with quality which is our target.

* Target - quality (dependant variable)

* Sulphates, alcohols, citric acid - exploratory (independent) variable which are high positive correlated with quality.

* We are showing the plot and R^2 , Root mean square error.

* Generally RMSE should be less and preferable than R^2

* for the given dataset, there are no null values and R^2 is less than RMSE

**CODE:**

`import pandas as pd`

`import numpy as np`

`import matplotlib.pyplot as plt`

`from sklearn.preprocessing import LabelEncoder`

`train = pd.read_csv('winequality-red.csv')`


`#Working with Numeric `

`numeric_features = train.select_dtypes(include=[np.number])`

`corr = numeric_features.corr()`

`print (corr['quality'].sort_values(ascending=False)[:-1], '\n')`

`print (corr['quality'].sort_values(ascending=False)[:3], '\n')`

`##Null values`

`nulls = pd.DataFrame(train.isnull().sum().sort_values(ascending=False)[:25])`

`nulls.columns = ['Null Count']`

`nulls.index.name = 'Feature'`

`print(nulls)`

`##handling the missing value`

`data = train.select_dtypes(include=[np.number]).interpolate().dropna()`

`print(sum(data.isnull().sum() != 0))`

`train = data.apply(LabelEncoder().fit_transform)`

`##Build a multiple model`

`y = data['quality']`

`X = data.drop(['sulphates', 'alcohol', 'citric acid'], axis=1)`

`from sklearn.model_selection import train_test_split`

`X_train, X_test, y_train, y_test = train_test_split(`
    
                                    `X, y, random_state=42, test_size=.33)`

`from sklearn import linear_model`

`lr = linear_model.LinearRegression()`

`model = lr.fit(X_train, y_train)`

`##Evaluate the performance and visualize results`

`print ("R^2 is: \n", model.score(X_test, y_test))`

`predictions = model.predict(X_test)`

`from sklearn.metrics import mean_squared_error`

`print ('RMSE is: \n', mean_squared_error(y_test, predictions))`

`##visualize`

`actual_values = y_test`

`plt.scatter(predictions, actual_values, alpha=.75,`
            
            `color='b') #alpha helps to show overlapping data`

`plt.xlabel('Predicted ') # exploratory values`

`plt.ylabel('Actual') #quality values`

`plt.title('Multiple Regression Model')`

`plt.show()`

### **Output:**

correlation output

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP5/Documentation/Task2-correlation.PNG)

Null values, R^2 and RMSE Output

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP5/Documentation/Task2-Nullcount%20and%20RMSE.PNG)


![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP5/Documentation/Task2-figure1.PNG)

## **Conclusion:**

Linear regression model is used for a dataset which has one dependant variable and one exploratory variable -> y=Mx+b

Multiple Regression model is used for a dataser which has one dependant variable and two or more exploratory variables -> y=MX1 +MX2+MX3+....+b


## **References:**

[https://towardsdatascience.com/linear-regression-with-example-8daf6205bd49](https://towardsdatascience.com/linear-regression-with-example-8daf6205bd49)

[https://www.dataquest.io/blog/kaggle-getting-started/](https://www.dataquest.io/blog/kaggle-getting-started/)

[https://en.wikipedia.org/wiki/Linear_regression](https://en.wikipedia.org/wiki/Linear_regression)

[https://towardsdatascience.com/linear-regression-detailed-view-ea73175f6e86](https://towardsdatascience.com/linear-regression-detailed-view-ea73175f6e86)


