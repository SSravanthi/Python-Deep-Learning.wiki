**Module 2 : ICP6**

**Overview:**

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

**Problem Given statement:**

1.Add one more hidden layer to autoencoder

2. visualize the inputand reconstructed representationof the autoencoder using Matplotlib

3. visualize the input, noisy inputand reconstructed representation(denosed output)of the Denosing_Autoencoder using Matplotlib

4. plot lossand accuracy using the history object

**Features:**

Install Pycharm, python interpretor

Install keras and tensor libraries

Install matplot library

**Code and Ouput Snippets:**

Task 1: Adding a hidden layers to encoder

so here i have added two hidden layers of dense 128 & dense 64 to the encoder

then from the encoder , the compression factor will be parsed along with the encoded output to the decoder

Task 2: Visualizing the input, reconstructed and decoded ouptut

CODE for task 1, and task 2:

OUTPUT:



Task 3: To the above source code we add a noise factor 0.5 and to visualize the denosing output from the autoencoder algorithm for fashion_mnist dataset, which provides the predicted images from the noised images

CODE:

Output:

Task 4: Plotting the graph for loss and accuracy using history callback. We are using history to the autoencoder.fit and plotting the graph using tensorboard

**Reference:**
http://www.wildml.com/2015/12/implementing-a-cnn-for-text-classification-in-tensorflow/•https://towardsdatascience.com/a-walkthrough-of-convolutional-neural-network-7f474f91d7bd