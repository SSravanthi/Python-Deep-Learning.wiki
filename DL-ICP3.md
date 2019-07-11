**Module 2: ICP3**

**Overview:**

To discuss types of ANNs and Recurrent Neural Network.
Word Embedding.

**Use Case Description:**

1. Sentiment Analysis on the imdb dataset

**Problem Statement:**

1.In the code provided there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run

2.Add embedding layer to the model, did you experience any improvement?

3.Apply the code on 20_newsgroup data set we worked in the previous classes
from sklearn.datasets import fetch_20newsgroups
newsgroups_train =fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)

**Bonus question

1.Plot the loss and accuracy using history object.

2.Predict over one sample of data and check what will be the prediction for that

3.Plot loss and accuracy in Tensorboard.

**Features:**

* Install Python

* Install Keras library

* Install Tensorflow 

### Task 1:

**CODE:**

`from keras.models import Sequential`

`from keras import layers`

`from keras.preprocessing.text import Tokenizer`

`import pandas as pd`

`from sklearn import preprocessing`

`from sklearn.model_selection import train_test_split`

`from keras.layers import Embedding`

`import matplotlib.pyplot as plt`

`import numpy as np`

`from keras.layers import Flatten`

`from keras.callbacks import TensorBoard`

`df = pd.read_csv('imdb_master.csv',encoding='latin-1')`

`print(df.head())`

`sentences = df['review'].values`

`y = df['label'].values`

`#tokenizing data`

`tokenizer = Tokenizer(num_words=2000)`

`tokenizer.fit_on_texts(sentences)`

`#getting the vocabulary of data`

`sentences = tokenizer.texts_to_matrix(sentences)`

`le = preprocessing.LabelEncoder()`

`y = le.fit_transform(y)`

`X_train, X_test, y_train, y_test = train_test_split(sentences, y, test_size=0.25, random_state=1000)`

`# Number of features`

`#print(input_dim)`

`model = Sequential()`

`model.add(layers.Dense(300,input_dim=2000, activation='relu'))`

`model.add(layers.Dense(3,activation='softmax'))`

`model.compile(loss='sparse_categorical_crossentropy',optimizer='adam',metrics=['acc'])`

`history=model.fit(X_train[0:2000],y_train[0:2000], epochs=3, verbose=True, validation_data=(X_test,y_test), batch_size=256)`

`[test_loss, test_acc] = model.evaluate(X_test, y_test)`

`print("Evaluation result on Test Data : Loss = {}, accuracy = {}".format(test_loss, test_acc))`

**OUTPUT:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP3/Documentation/Task1%20output.PNG)


### Task 2:

**CODE:**

`from keras.models import Sequential`

`from keras import layers`

`from keras.preprocessing.text import Tokenizer`

`import pandas as pd`

`from sklearn import preprocessing`

`from sklearn.model_selection import train_test_split`

`from keras.layers import Embedding`

`import matplotlib.pyplot as plt`

`import numpy as np`

`from keras.layers import Flatten`

`from keras.callbacks import TensorBoard`

`df = pd.read_csv('imdb_master.csv',encoding='latin-1')`

`print(df.head())`

`sentences = df['review'].values`

`y = df['label'].values`

`#tokenizing data`

`tokenizer = Tokenizer(num_words=2000)`

`tokenizer.fit_on_texts(sentences)`

`#getting the vocabulary of data`

`sentences = tokenizer.texts_to_matrix(sentences)`

`le = preprocessing.LabelEncoder()`

`y = le.fit_transform(y)`

`X_train, X_test, y_train, y_test = train_test_split(sentences, y, test_size=0.25, random_state=1000)`

`# Number of features`

`#print(input_dim)`

`model = Sequential()`

`model.add(Embedding(2000, 50, input_length=2000))`

`model.add(Flatten())`

`model.add(layers.Dense(300,input_dim=2000, activation='relu'))`

`model.add(layers.Dense(3,activation='softmax'))`

`model.compile(loss='sparse_categorical_crossentropy',optimizer='adam',metrics=['acc'])`

`history=model.fit(X_train[0:2000],y_train[0:2000], epochs=3, verbose=True, validation_data=(X_test,y_test), batch_size=256)`

`[test_loss, test_acc] = model.evaluate(X_test, y_test)`

`print("Evaluation result on Test Data : Loss = {}, accuracy = {}".format(test_loss, test_acc))`

**OUTPUT:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP3/Documentation/Task%202%20Output.PNG)


### Task 3:

**CODE:**

`from keras import Sequential`

`from keras.datasets import mnist`

`import numpy as np`

`import matplotlib.pyplot as plt`

`from keras.layers import Dense`

`from keras.utils import to_categorical`

`from keras.models import load_model`

`from sklearn.datasets import fetch_20newsgroups`

`newsgroups_train =fetch_20newsgroups(subset='train', shuffle=True)`

`#process the data`

`#1. convert each image of shape 28*28 to 784 dimensional which will be fed to the network as a single feature`

`dimData = np.prod(train_images.shape[1:])`

`train_data = train_images.reshape(train_images.shape[0],dimData)`

`test_data = test_images.reshape(test_images.shape[0],dimData)`

`#convert data to float and scale values between 0 and 1`

`train_data = train_data.astype('float')`

`test_data = test_data.astype('float')`

`#scale data`

`train_data /=255.0`

`test_data /=255.0`

`#change the labels frominteger to one-hot encoding`

`train_labels_one_hot = to_categorical(train_labels)`

`test_labels_one_hot = to_categorical(test_labels)`

`#creating network`

`model = Sequential()`

`model.add(Dense(512, activation='relu', input_shape=(dimData,)))`

`model.add(Dense(512, activation='relu'))`

`model.add(Dense(10, activation='softmax'))`

`model.compile(optimizer='rmsprop', loss='categorical_crossentropy', metrics=['accuracy'])`

`history = model.fit(train_data, train_labels_one_hot, batch_size=256, epochs=5, verbose=1,`
                `validation_data=(test_data, test_labels_one_hot))`

`[test_loss, test_acc] = model.evaluate(test_data, test_labels_one_hot)`

`print("Evaluation result on Test Data : Loss = {}, accuracy = {}".format(test_loss, test_acc))`

`# summarize history for accuracy`

`N = 5`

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

**OUTPUT:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP3/Documentation/Task%203%20Output.PNG)

### Task 4:

**CODE:**

`from keras.models import Sequential`

`from keras import layers`

`from keras.preprocessing.text import Tokenizer`

`import pandas as pd`

`from sklearn import preprocessing`

`from sklearn.model_selection import train_test_split`

`from keras.layers import Embedding`

`import matplotlib.pyplot as plt`

`import numpy as np`

`from keras.layers import Flatten`

`from keras.callbacks import TensorBoard`

`df = pd.read_csv('imdb_master.csv',encoding='latin-1')`

`print(df.head())`

`sentences = df['review'].values`

`y = df['label'].values`

`#tokenizing data`

`tokenizer = Tokenizer(num_words=2000)`

`tokenizer.fit_on_texts(sentences)`

`#getting the vocabulary of data`

`sentences = tokenizer.texts_to_matrix(sentences)`

`le = preprocessing.LabelEncoder()`

`y = le.fit_transform(y)`

`X_train, X_test, y_train, y_test = train_test_split(sentences, y, test_size=0.25, random_state=1000)`

`# Number of features`

`#print(input_dim)`

`model = Sequential()`

`model.add(Embedding(2000, 50, input_length=2000))`

`model.add(Flatten())`

`model.add(layers.Dense(300,input_dim=2000, activation='relu'))`

`model.add(layers.Dense(3,activation='softmax'))`

`model.compile(loss='sparse_categorical_crossentropy',optimizer='adam',metrics=['acc'])`

`history=model.fit(X_train[0:2000],y_train[0:2000], epochs=5, verbose=True, validation_data=(X_test,y_test), batch_size=256)`

`[test_loss, test_acc] = model.evaluate(X_test, y_test)`

`print("Evaluation result on Test Data : Loss = {}, accuracy = {}".format(test_loss, test_acc))`

`# summarize history for accuracy`

`N = 5`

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


**OUTPUT:**

`![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP3/Documentation/Bonus%201%20Output.PNG)`

`### Task 6:`

`**CODE:**`

`!wget https://bin.equinox.io/c/4VmDzA7iaHb/ngrok-stable-linux-amd64.zip`

`!unzip ngrok-stable-linux-amd64.zip`

`from keras.models import Sequential`

`from keras import layers`

`from keras.preprocessing.text import Tokenizer`

`import pandas as pd`

`from sklearn import preprocessing`

`from sklearn.model_selection import train_test_split`

`from keras.layers import Embedding`

`import matplotlib.pyplot as plt`

`import numpy as np`

`from keras.callbacks import TensorBoard`


`LOG_DIR = './log'`

`get_ipython().system_raw(`
    `'tensorboard --logdir {} --host 0.0.0.0 --port 6006 &'`
    `.format(LOG_DIR)`
`)`

`get_ipython().system_raw('./ngrok http 6006 &')`

`! curl -s http://localhost:4040/api/tunnels | python3 -c \`

    `"import sys, json; print(json.load(sys.stdin)['tunnels'][0]['public_url'])"`

`df = pd.read_csv('imdb_master.csv',encoding='latin-1')`

`print(df.head())`

`sentences = df['review'].values`

`y = df['label'].values`

`#tokenizing data`

`tokenizer = Tokenizer(num_words=2000)`

`tokenizer.fit_on_texts(sentences)`

`#getting the vocabulary of data`

`sentences = tokenizer.texts_to_matrix(sentences)`

`le = preprocessing.LabelEncoder()`

`y = le.fit_transform(y)`

`X_train, X_test, y_train, y_test = train_test_split(sentences, y, test_size=0.25, random_state=1000)`

`# Number of features`

`#print(input_dim)`

`model = Sequential()`

`# model.add(layers.Dense(300,input_dim=500, activation='relu'))`

`model.add(layers.Dense(100,activation='sigmoid'))`

`model.compile(loss='sparse_categorical_crossentropy',optimizer='adam',metrics=['acc'])`

`tbCallBack = TensorBoard(log_dir='./log', histogram_freq=1,`
                          `write_graph=True,`
                          `write_grads=True,`
                          `batch_size=256,`
                         `write_images=True)`

`model.fit(X_train, y_train,`
          `batch_size=256,`
          `epochs=2,`
          `verbose=1,`
          `validation_data=(X_test, y_test),`
          `callbacks=[tbCallBack])`

`# history=model.fit(X_train,y_train, epochs=3, verbose=True, validation_data=(X_test,y_test), batch_size=256)`

`[test_loss, test_acc] = model.evaluate(X_test, y_test)`

`print("Evaluation result on Test Data : Loss = {}, accuracy = {}".format(test_loss, test_acc))`

`# summarize history for accuracy`

`N = 3`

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

**OUTPUT:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP3/Documentation/tens1.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP3/Documentation/tens2.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP3/Documentation/tens3.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP3/Documentation/tens4.PNG)

**References:**

https://deeplearning4j.org/word2vec.html

https://towardsdatascience.com/tagged/word2vechttps://medium.com/@Aj.Cheng/word2vec-3b2cc79d674

https://medium.com/tag/word2vechttps://www.analyticsvidhya.com/blog/2017/06/word-embeddings-count-word2veec/

http://mccormickml.com/2016/04/19/word2vec-tutorial-the-skip-gram-model/

https://becominghuman.ai/how-does-word2vecs-skip-gram-work-f92e0525def4