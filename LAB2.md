# **CS5590 0002/PYTHON LAB -2**


# **Team Members**
***

* Naveena Madepally - 21
* Thoshitha Movva – 26
* Sravanthi Somalaraju – 36

***

# **Introduction**

This lab report is about the Deep learning models and libraries. Machine learning Algorithms like Linear and Logistic Regression, Graph using TensorFlow to display Loss and Accuracy, Parameters like (Optimizer, learning rate, batch size, activation function). Image classification and Text classification using CNN – Convolutional Neural Networks, LSTM- Long Short-Term Memory.

# **Objective**

To create exposure and to get familiar with the Keras Libraries and Tensor Flow is the main goal of this lab work. So, we are performing the below tasks by using above concepts.

•Create a Linear Regression on chosen dataset, plot the graph using TensorBoard and observe the loss changing the following parameters – learning rate, batch size, optimizer, activation function.

•Create a Logistic Regression on chosen dataset, plot the graph using TensorBoard and observe the loss changing the hyperparameter and report the accuracy changes.

•Implement Text Classification on a chosen dataset using CNN model.

•Implement Text Classification on a chosen dataset using LSTM model.

•Compare the accuracy of the CNN and LSTM for the above text classification.

•Implement the Image Classification on a chosen dataset using CNN model.

# **TASK 1: Implementing a Linear Regression model on boston houisng dataset.**

**Approach:**

* Firstly import all the keras libraries

* Load the “boston_housing dataset” and train the dataset

* Preprocess the data and remove the missing values.

* Build the model to test from the trained values, to fit into the model. 

**Workflow**

For this chosen “boston housing dataset” for which we are trying to predict the value of the house, with all the independent labels, we have imported keras libraries.
 
![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LinearRegression/Task1_code%20screenshots/Task%201_c%201.PNG)

Load the dataset
 
![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LinearRegression/Task1_code%20screenshots/Task%201_c%202.PNG)

We are taking the maximum length in words for padding the dataset. Data is split into training and test data. And then we train the neural network.
 
![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LinearRegression/Task1_code%20screenshots/Task%201_c%203.PNG)

Here we are using a hidden layer of 16 neurons and finally using the sigmoid activation function to process the output.

![]( https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LinearRegression/Task1_code%20screenshots/Task%201_c%204.PNG) 

1.a. In the question asked to show the graph on tensorboard. For that and also for fitting the model code is as follows.
 
![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LinearRegression/Task1_code%20screenshots/Task%201_c%205.PNG)

**Output:**
 
![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LinearRegression/op_epochs.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LinearRegression/op_optimizer.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LinearRegression/op_maingraph.PNG)

![]( https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LinearRegression/op_loss.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LinearRegression/op_accuracy.PNG)
 

1.b. A. Learning Rate: We have changed the learning rate for the optimizers and checked the loss and found that the minimum learning rate gives more accuracy for the model. We have tried with the learning rate values of 0.0001 and 0.01 and got less loss at value of 0.0001.

https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/Task%202_code%20screenshots/Task%202_c%208.PNG
 
C.Optimizer: We have used different optimizers like Adam, SGD, Adagrad and RMSprop in our code and found that the optimizer Adam gave more accurate model when compared to others. Because Adam combines the two SGD extensions Adagrad and RMSprop and thereby yields better accuracy.

https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/Task%202_code%20screenshots/Task%202_c%208.PNG
 
 
D.Activation Function: We have used two types of activation functions which are ‘relu’ and ‘sigmoid’ and observed the performance of the model. We found that relu yields better performance of the model when compared to sigmoid by observing the loss.

![]( https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LinearRegression/Task1_code%20screenshots/Task%201_c%207.PNG) 


# **Task 2: Implementing a Logistic Regression on the chosen dataset i.e., “heart.csv”**

**Approach**

* Firstly import all the keras libraries

* Load the “heart dataset” and train the dataset

* Preprocess the data and remove the missing values.

* Build the model to test from the trained values, to fit into the model.
 
**Workflow**

Imported the keras libraries and loaded the dataset of heart disease

Normalizing the data
 
Code to show the tensorboard loss and accuracy graph
 
![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/Task%202_code%20screenshots/Task%202_c%201.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/Task%202_code%20screenshots/Task%202_c%202.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/Task%202_code%20screenshots/Task%202_c%203.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/Task%202_code%20screenshots/task%202_c%204.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/Task%202_code%20screenshots/Task%202_c%205.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/Task%202_code%20screenshots/Task%202_c%206.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/Task%202_code%20screenshots/Task%202_c%207.PNG)

C.We have changed three parameters which are Learning rate, Batch size and and optimizers (Adam and SGD) and found that accuracy has increased by changing these parameters.
Code

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/Task%202_code%20screenshots/Task%202_c%208.PNG)


**Output:**

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/op_1.PNG)

![]( https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/op_epochs1.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/op_epochs2.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/op_epochs3.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/op_maingraph.PNG)

![]( https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/op_accuracy.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/LogisticRegression/op_loss.PNG)

# **Task 3: Implementing the text classification using CNN for the spam dataset**

**Approach**

* We have downloaded the given dataset “ spam.csv”

* Imported the keras libraries and convolutional neural network

 
**Workflow**

We are defining functions to get the data from the train dataset and test dataset
  
* Tokenizing the lines and return the tokenizer

* Defining the maximum length of lines in the trained dataset

* Encodding the text with the arguments passing “tokenizer, lines, length”
 
We are defining a model with kernel size and adam optimizer
 
 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/Task%203_code%20screenshots/Task%203_c%201.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/Task%203_code%20screenshots/Task%203_c%202.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/Task%203_code%20screenshots/Task%203_c%203.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/Task%203_code%20screenshots/Task%203_c%204.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/Task%203_code%20screenshots/Task%203_c%205.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/Task%203_code%20screenshots/Task%203_c%206.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/Task%203_code%20screenshots/Task%203_c%207.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/Task%203_code%20screenshots/task%203_c%208.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/Task%203_code%20screenshots/task%203_c%209.PNG)
 

**Output**
   
![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/op_1.PNG)

![]( https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/op_2.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/op_accuracy.PNG)


# **Task 4: Implementing the Text Classification on the same dataset above using LSTM**

**Approach**

We are using the same dataset and performing the LSTM text classification 

**Workflow**

Importing all keras libraries and tensor board to perform loss and accuracy graph
 
Read the spam dataset and keeping the only necessary columns. For the data columns we are taking v1 and v2 labels to perform the text classification on the spam dataset
 
Creating the model to build the LSTM and dropouts which returns the model with optimizer, categorical_crossentropy, accuracy.
  
We are taken a batch size 32 and epochs 5 to fit the model 

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_LSTM/Task%204_code%20screenshots/Task%204_c%201.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_LSTM/Task%204_code%20screenshots/Task%204_c%202.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_LSTM/Task%204_code%20screenshots/Task%204_c%203.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_LSTM/Task%204_code%20screenshots/Task%204_c%204.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_LSTM/Task%204_code%20screenshots/Task%204_c%205.PNG)

**Output**   

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_LSTM/op_1.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_LSTM/op_score.PNG)

![]( https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_LSTM/op_maingraph.PNG)

![]( https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_LSTM/Op_accuracy.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_LSTM/op_loss.PNG)

# **Task 5: Compare the results of CNN and LSTM text classification**

When compared the results of CNN and LSTM models we observed that for the text classification of this dataset LSTM model has more accuracy than CNN model. That is LSTM model has around 98% accuracy whereas LSTM has around 83% accuracy. Therefore we prefer to use LSTM model for the text classification of this dataset.
Also we have changed the parameters like optimizer from Adam to SGD and learning rate from 0.0001 to 0.01 and activation function from ‘relu’ to ‘tanh’. After making all these changes we have observed that a model with activation function ‘relu’ and optimizer Adam and with minimum learning rate yields better performance with more accuracy.

**Accuracy for CNN and LSTM:**
 
![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_CNN/op_accuracy.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/TextClassification_LSTM/op_score.PNG)


# **Task 6: Implementing the image classification on the chosen dataset “cifar100.csv”**

•We have used the “cifar100.csv dataset

•By pre-processing the data we are performing the image classfication and predicting the fisrt four images

**Workflow**

* Imported the keras libraries for cnn to perform the image classification.

* We have also installed tensorboard libraries to perform the loss and accuracy

* We are predicted the first four images. 

* Normalized the data inputs from 0-255 to 0.0 -1.0,

* We have used one hot encoding to fix the matrix

* Then we have created the model “ sequential” added the convolutional layers and dropout, maximum pooling layer, flattenlayer, added more dense layer 512,1024 neurons and finally used a softmax activation
 
 
 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/Task%206_code%20screenshots/Task%206_c%201.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/Task%206_code%20screenshots/Task%206_c%202.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/Task%206_code%20screenshots/task%206_c%203.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/Task%206_code%20screenshots/task%206_c%204.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/Task%206_code%20screenshots/Task%206_c%205.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/Task%206_code%20screenshots/Task%206_c%206.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/Task%206_code%20screenshots/Task%206_c%207.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/Task%206_code%20screenshots/Task%206_c%208.PNG)

 ![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/Task%206_code%20screenshots/task%206_c%209.PNG)
 
**Output**
   
![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/op_1.PNG) 

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/op_CNN.PNG)

![]( https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/op_predicted%20images.PNG)

![]( https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/op_maingraph.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/op_accuracy.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/LAB2/Documentation/ImageClassification/op_loss.PNG)

# **Conclusion:**

From the above tasks, we have keen understanding on machine learning concepts, we are able to visualize the datasets like boston housing dataser , heart disease dataset and spam dataset to do text classification with CNN and LSTM models to know which model fits better to the dataset.
 
# **Contribution:**

**Task 1: Program and Implementation by Naveena – 100%**

**Task 2: Program and Implementation by Sravanthi – 100%**

**Task 3: Program and Implementation by Thoshitha – 100 %**

**Task 4: Program and Implementation by Thoshitha – 100 %**

**Task 5: Program and Implementation by Naveena – 100 %**

**Task 6: Program and Implementation by Sravanthi – 100%**

**Wiki and Report document by Sravanthi - 50 % and Naveena - 50%**

**Video for lab is done by Thoshitha - 100%**

**Link for Video:** https://youtu.be/lz-Iaabb688

**Link for Wiki**: https://github.com/SSravanthi/Python-Deep-Learning/wiki/LAB2

# **References:**

•https://www.geeksforgeeks.org/python-programming-language/

•https://medium.com/explore-artificial-intelligence/an-introduction-to-recurrent-neural-networks-72c97bf0912


