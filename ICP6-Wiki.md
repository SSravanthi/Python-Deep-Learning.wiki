**Module-1 ICP6**

**Problem Statement:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP6/Documentation/icp.PNG)

## **Task 1:**

### **K-Means Clustering and its silhoutte score**

When we have an input x and we apply a function for the input x to predict an output y. Difference between the actual output and predicted output is the error. Our goal with machine learning algorithm is to generate a model which minimizes the error of the test data set.

Clustering is the grouping of objects together so that objects belonging in the same group (cluster) are more similar to each other than those in other groups (clusters). Clustering is an unsupervised learning algorithm that will attempt to group similar clusters together in your data.The overall goal is to divide data into distinct groups such that observations within each group are similar.

K- Means Algorithm: 

* Choose a number of Clusters “K”.

* Randomly assign each point to a cluster.

* Until clusters stop changing, repeat the following:

* For each cluster, compute the cluster centroid by taking the mean vector of points in the cluster.

* Assign each data point to the cluster for which the centroid is the closest.

**Output:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP6/Documentation/Kmeans%20elbow.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP6/Documentation/Kmeans%20output%20silhoute%20score.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP6/Documentation/cluster%20fig1.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP6/Documentation/cluster%20fig2.PNG)

**Task 2:**

For the same dataset finding the PCA and to the resulted PCA , we are applying K-Means algorithm. To check the score are improved. The minimum the value the better the algorithm.

**Output: **

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP6/Documentation/PCA%20output.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP6/Documentation/fig%20with%20PCA.PNG)



References:

[http://www-bcf.usc.edu/~gareth/ISL/ISLR%20Sixth%20Printing.pdf](http://www-bcf.usc.edu/~gareth/ISL/ISLR%20Sixth%20Printing.pdf)

[https://web.stanford.edu/~schmit/cme193/lec/lec5.pdf](https://web.stanford.edu/~schmit/cme193/lec/lec5.pdf)

[http://machinelearningmastery.com/machine-learning-in-python-step-by-step/](http://machinelearningmastery.com/machine-learning-in-python-step-by-step/)

[http://scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html](http://scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html)

[https://www.analyticsvidhya.com/blog/2015/08/comprehensive-guide-regression/](https://www.analyticsvidhya.com/blog/2015/08/comprehensive-guide-regression/)

[http://scikit-learn.org/stable/modules/clustering.html](http://scikit-learn.org/stable/modules/clustering.html)

[http://scikit-learn.org/stable/auto_examples/cluster/plot_kmeans_digits.html](http://scikit-learn.org/stable/auto_examples/cluster/plot_kmeans_digits.html)

[http://www.kdnuggets.com/2015/11/seven-steps-machine-learning-python.html/2](http://www.kdnuggets.com/2015/11/seven-steps-machine-learning-python.html/2)

[http://beancoder.com/linear-regression-stock-prediction/](http://beancoder.com/linear-regression-stock-prediction/)

[https://github.com/tarlen5/coursera_ml/blob/master/unit6/ex2_sklearn](https://github.com/tarlen5/coursera_ml/blob/master/unit6/ex2_sklearn)

[https://www.kaggle.com/bburns/iris-exploration-pca-k-means-and-gmm-clustering](https://www.kaggle.com/bburns/iris-exploration-pca-k-means-and-gmm-clustering)

[https://towardsdatascience.com/pca-using-python-scikit-learn-e653f8989e6](https://towardsdatascience.com/pca-using-python-scikit-learn-e653f8989e60)

