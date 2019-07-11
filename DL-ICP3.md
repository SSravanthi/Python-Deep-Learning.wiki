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

### Task 3:

**CODE:**

**OUTPUT:**

### Task 4:

**CODE:**

**OUTPUT:**

### Task 5:

**CODE:**

**OUTPUT:**

### Task 6:

**CODE:**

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