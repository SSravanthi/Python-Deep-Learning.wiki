**Module 2: ICP2**

**Overview:**

In this lesson, we are going to discuss Neural Network, Backpropagation, Activation Function,Linear Regression, Cost/Loss Functions, Gradient Descent (Optimization Algorithm) and Learning Rate.

**Use Case Description:**

Image Classification on hand written digits

**Problem Statement:**

1.using the history object in the sourcecode, plot the loss and accuracy for both training data and validation data. (try to analyze if the model had the overfitting or not?)

2.plot one of the images in the test data, and then do inferencing to check what isthe prediction of the fitted model on that single image in the test data

3.We had used 2 hidden layers and relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens

** Bonus point
Run the same code without scaling the images, how the accuracy changes?

**Features:**

Install pycharm, keras library and tensorflow

**Task 1:**

By using the "history" object, plot the loss and accuracy for the trained dataset and test dataset.

**Code:**

`model.compile(optimizer='rmsprop', loss='categorical_crossentropy', metrics=['accuracy'])`

`history = model.fit(train_data, train_labels_one_hot, batch_size=256, epochs=20, verbose=1,`
                `validation_data=(test_data, test_labels_one_hot))`

`[test_loss, test_acc] = model.evaluate(test_data, test_labels_one_hot)`

`print("Evaluation result on Test Data : Loss = {}, accuracy = {}".format(test_loss, test_acc))`

`# summarize history for accuracy`

`N = 20`

`#plt.style.use("ggplot")`

`plt.figure()`

`plt.plot(np.arange(0, N), history.history["loss"], label="train_loss")`

`plt.plot(np.arange(0, N), history.history["val_loss"], label="val_loss")`

`plt.plot(np.arange(0, N), history.history["acc"], label="train_acc")`

`plt.plot(np.arange(0, N), history.history["val_acc"], label="val_acc")`

`plt.title("Training Loss and Accuracy on Dataset")`

`plt.xlabel("Epoch #")`

`plt.ylabel("Loss/Accuracy")`

`plt.legend(loc="lower left")`

`plt.savefig("plot.png")`

**Output:**
For the given history object, to the taken epochs, the accuracy is minimum and the loss is also minimum.

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/DL%20ICP2/Documentation/T1-loss%20Acc%20values.PNG)


![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/DL%20ICP2/Documentation/T1-%20loss%20and%20accuracy.PNG)


**Task 2:**

predict the image for the taken samples or classes in dataset

**Code:**

`#loading and predicting the model`

`predictions = model.predict(test_data[[10],:], batch_size=1)`

`print(predictions)`

`predict_classes = model.predict_classes(test_data[[10],:])`

`print(predict_classes)`

`plt.imshow(test_images[10].reshape((28, 28)), cmap = 'gray')`

`plt.title("This is:" + str(predict_classes[0]))`

`plt.show()`


**Output:**
For the taken predict classes , it is showing the image for "0" 

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/DL%20ICP2/Documentation/T2-predict.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/DL%20ICP2/Documentation/T2-predicted%20image.PNG)


**Task 3:**

Added dense layers and Change activation to tanh.

**Code:**

`#creating network`

`model = Sequential()`

`model.add(Dense(512, activation='relu', input_shape=(dimData,)))`

`model.add(Dense(512, activation='relu'))`

`#Added layers`

`model.add(Dense(450, activation='tanh'))`

`model.add(Dense(650, activation='tanh'))`

`model.add(Dense(10, activation='softmax'))`

**Output:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/DL%20ICP2/Documentation/T3-tanh%20and%20added%20layers.PNG)

**Bonus:**

Removed the scaling data, it showing the greater loss and better accuracy

**Code:**

`#scale data`

`#train_data /=255.0`

`#test_data /=255.0`

**Output:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/DL%20ICP2/Documentation/Bonus-without%20scaling%20data.PNG)



