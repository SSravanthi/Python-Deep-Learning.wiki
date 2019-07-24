## **Module 2 : ICP6**

## **Overview:**

To discuss types and applications of Autoencoder.

Use Case Description:
1. Simple autoencoder-Reconstructing the existing image, which will contain most important features of the image

2. Stacked autoencoder

Programming elements:

1. Basics of Autoencoders

2. Role of Autoencoders in unsupervised learning

3. Types of Autoencoders 

4. Use case: Simple autoencoder-Reconstructing the existing image, which will contain most important features of the image 

5. Use case: Stacked autoencoder

## **Problem Given statement:**

1.Add one more hidden layer to autoencoder

2. visualize the inputand reconstructed representationof the autoencoder using Matplotlib

3. visualize the input, noisy inputand reconstructed representation(denosed output)of the Denosing_Autoencoder using Matplotlib

4. plot lossand accuracy using the history object

## **Features:**

Install Pycharm, python interpretor

Install keras and tensor libraries

Install matplot library

**Code and Ouput Snippets:**

### **Task 1:** Adding a hidden layers to encoder

so here i have added two hidden layers of dense 128 & dense 64 to the encoder

then from the encoder , the compression factor will be parsed along with the encoded output to the decoder

### **Task 2:** Visualizing the input, reconstructed and decoded outtut

### **Task 4:** Plotting the graph for loss and accuracy using history callback. We are using history to the autoencoder.fit and plotting the graph using tensorboard



**CODE for task 1,task 2 and task 4:**

`from keras.layers import Input, Dense`

`from keras.models import Model`

`import os`

`from keras.callbacks import TensorBoard`

`from keras import regularizers`

`# this is the size of our encoded representations`

`encoding_dim = 32  # 32 floats -> compression of factor 24.5, assuming the input is 784 floats`

`# this is our input placeholder`

`input_img = Input(shape=(784,))`

`encoded = Dense(128, activation='relu')(input_img)`

`encoded = Dense(64, activation='relu')(encoded)`

`# "encoded" is the encoded representation of the input`

`encoded = Dense(encoding_dim, activation='relu', activity_regularizer=regularizers.l1(1e-7))(encoded)`

`# "decoded" is the lossy reconstruction of the input`

`decoded = Dense(784, activation='sigmoid')(encoded)`

`# this model maps an input to its reconstruction`

`autoencoder = Model(input_img, decoded)`

`# this model maps an input to its encoded representation`

`encoder = Model(input_img, encoded)`

`# create a placeholder for an encoded (32-dimensional) input`

`encoded_input = Input(shape=(encoding_dim,))`

`# retrieve the last layer of the autoencoder model`

`decoder_layer = autoencoder.layers[-1]`


`# create the decoder model`

`decoder = Model(encoded_input, decoder_layer(encoded_input))`

`autoencoder.compile(optimizer='adadelta', loss='binary_crossentropy', metrics=['accuracy'])`

`from keras.datasets import mnist, fashion_mnist`

`import numpy as np`

`#We will  normalize all values between  0 and 1 and we will  flatten the 28x28 images into vectors of size 784.`

`(x_train, _), (x_test, _) = fashion_mnist.load_data()`

`x_train = x_train.astype('float32') / 255.`

`x_test = x_test.astype('float32') / 255.`

`x_train = x_train.reshape((len(x_train), np.prod(x_train.shape[1:])))`

`x_test = x_test.reshape((len(x_test), np.prod(x_test.shape[1:])))`

`from tensorboardcolab import *`

`tbc=TensorBoardColab()`

`history=autoencoder.fit(x_train, x_train,`
                `epochs=50,`
                `batch_size=256,`
                `shuffle=True,`
                `validation_data=(x_test, x_test),callbacks=[TensorBoardColabCallback(tbc)])`

`# encode and decode some digits`

`# note that we take them from the test set`

`encoded_imgs = encoder.predict(x_test)`

`decoded_imgs = decoder.predict(encoded_imgs)`

`import matplotlib.pyplot as plt`

`n = 10  # how many digits we will display`

`plt.figure(figsize=(20, 4))`

`for i in range(n):`

    `# display original`

    `ax = plt.subplot(2, n, i + 1)`

    `plt.imshow(x_test[i].reshape(28, 28))`

    `plt.gray()`

    `ax.get_xaxis().set_visible(False)`

    `ax.get_yaxis().set_visible(False)`

    `# display reconstruction`

    `ax = plt.subplot(2, n, i + 1 + n)`

    `plt.imshow(decoded_imgs[i].reshape(28, 28))`

    `plt.gray()`

    `ax.get_xaxis().set_visible(False)`

    `ax.get_yaxis().set_visible(False)`

`plt.show()`


**OUTPUT:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-%20ICP6/Documentation/plot%20for%20autoencoder.PNG)

Loss and Accuracy:

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-%20ICP6/Documentation/Autoencoder_accuracy.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-%20ICP6/Documentation/Autoencoder_accuracy.PNG)

### **Task 3:** To the above source code we add a noise factor 0.5 and to visualize the denosing output from the autoencoder algorithm for fashion_mnist dataset, which provides the predicted images from the noised images

### **Task 4:** Plotting the graph for loss and accuracy using history callback. We are using history to the autoencoder.fit and plotting the graph using tensorboard


**CODE:**


`from keras.layers import Input, Dense`

`from keras.models import Model`

`import os`

`from keras.callbacks import TensorBoard`

`from keras import regularizers`

`# this is the size of our encoded representations`

`encoding_dim = 32  # 32 floats -> compression of factor 24.5, assuming the input is 784 floats`

`# this is our input placeholder`

`input_img = Input(shape=(784,))`

`encoded = Dense(128, activation='relu')(input_img)`

`encoded = Dense(64, activation='relu')(encoded)`

`# "encoded" is the encoded representation of the input`

`encoded = Dense(encoding_dim, activation='relu', activity_regularizer=regularizers.l1(1e-7))(encoded)`

`# "decoded" is the lossy reconstruction of the input`

`decoded = Dense(784, activation='sigmoid')(encoded)`

`# this model maps an input to its reconstruction`

`autoencoder = Model(input_img, decoded)`

`# this model maps an input to its encoded representation`

`encoder = Model(input_img, encoded)`

`# create a placeholder for an encoded (32-dimensional) input`

`encoded_input = Input(shape=(encoding_dim,))`

`# retrieve the last layer of the autoencoder model`

`decoder_layer = autoencoder.layers[-1]`


`# create the decoder model`

`decoder = Model(encoded_input, decoder_layer(encoded_input))`

`autoencoder.compile(optimizer='adadelta', loss='binary_crossentropy', metrics=['accuracy'])`

`from keras.datasets import mnist, fashion_mnist`

`import numpy as np`

`#We will  normalize all values between  0 and 1 and we will  flatten the 28x28 images into vectors of size 784.`

`(x_train, _), (x_test, _) = fashion_mnist.load_data()`

`x_train = x_train.astype('float32') / 255.`

`x_test = x_test.astype('float32') / 255.`

`x_train = x_train.reshape((len(x_train), np.prod(x_train.shape[1:])))`

`x_test = x_test.reshape((len(x_test), np.prod(x_test.shape[1:])))`

`#introducing noise`

`noise_factor = 0.5`

`x_train_noisy = x_train + noise_factor * np.random.normal(loc=0.0, scale=1.0, size=x_train.shape)`

`x_test_noisy = x_test + noise_factor * np.random.normal(loc=0.0, scale=1.0, size=x_test.shape)`

`from tensorboardcolab import *`

`tbc=TensorBoardColab()`

`history=autoencoder.fit(x_train, x_train,`
                `epochs=50,`
                `batch_size=256,`
                `shuffle=True,`
                `validation_data=(x_test_noisy, x_test_noisy),callbacks=[TensorBoardColabCallback(tbc)])`

`# encode and decode some digits`

`# note that we take them from the test set`

`encoded_imgs = encoder.predict(x_test_noisy)`

`decoded_imgs = decoder.predict(encoded_imgs)`

`import matplotlib.pyplot as plt`

`n = 10  # how many digits we will display`

`plt.figure(figsize=(20, 4))`

`for i in range(n):`

    `# display original`

    `ax = plt.subplot(2, n, i + 1)`

    `plt.imshow(x_test_noisy[i].reshape(28, 28))`

    `plt.gray()`

    `ax.get_xaxis().set_visible(False)`

    `ax.get_yaxis().set_visible(False)`

    `# display reconstruction`

    `ax = plt.subplot(2, n, i + 1 + n)`

    `plt.imshow(decoded_imgs[i].reshape(28, 28))`

    `plt.gray()`

    `ax.get_xaxis().set_visible(False)`

    `ax.get_yaxis().set_visible(False)`

`plt.show()`


**Output:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-%20ICP6/Documentation/plot%20for%20denoised_autoencoder.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-%20ICP6/Documentation/Denoised_Autoencoder_accuracy.PNG)

![](  https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-%20ICP6/Documentation/Denoised_autoencoder_loss.PNG)


**Reference:**

http://www.wildml.com/2015/12/implementing-a-cnn-for-text-classification-in-tensorflow/

https://towardsdatascience.com/a-walkthrough-of-convolutional-neural-network-7f474f91d7bd


