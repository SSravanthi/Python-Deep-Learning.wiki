**Module 2: ICP5**

**Overview:**

To discuss types of ANNs and Recurrent Neural Network.

Use Case Description:

1. Sentiment Analysis on the Twitter dataset 

Programming elements:

1. Basics of LSTM

2. Types of RNN

3. Use case: Sentiment Analysis on the Twitter data set

**Problem Given Statement:**

1.Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)

2.Apply GridSearchCV on the source code provided in the class

3.Apply the code on spamdata set availableinthesourcecode (text classification on the spam.csvdata set)

**Bonus**

Visualize Loss and Accuracy on the Tensorboard

**Features:**

Install Pycharm and Python Interpretor

Install Keras and TensorFlow libraries

**CODE and OUTPUT SNIPPETS**

**Source Code:**

`import numpy as np # linear algebra`

`import pandas as pd # data processing, CSV file I/O (e.g. pd.read_csv)`

`from sklearn.feature_extraction.text import CountVectorizer`

`from keras.preprocessing.text import Tokenizer`

`from keras.preprocessing.sequence import pad_sequences`

`from keras.models import Sequential`

`from keras.layers import Dense, Embedding, LSTM, SpatialDropout1D`

`from sklearn.model_selection import train_test_split`

`from keras.utils.np_utils import to_categorical`

`from keras.models import load_model`

`import re`

`from sklearn.preprocessing import LabelEncoder`

`data = pd.read_csv('Sentiment.csv')`

`#Keeping only the neccessary columns`

`data = data[['text','sentiment']]`

`data = data[data.sentiment != 'Neutral']`

`data = data[data.sentiment != "Neutral"]`

`data['text'] = data['text'].apply(lambda x: x.lower())`

`data['text'] = data['text'].apply((lambda x: re.sub('[^a-zA-z0-9\s]', '', x)))`

`print(data[data['sentiment'] == 'Positive'].size)`

`print(data[data['sentiment'] == 'Negative'].size)`

`for idx, row in data.iterrows():`
   
 `row[0] = row[0].replace('rt', ' ')`

`max_fatures = 2000`

`tokenizer = Tokenizer(num_words=max_fatures, split=' ')`

`tokenizer.fit_on_texts(data['text'].values)`

`X = tokenizer.texts_to_sequences(data['text'].values)`

`print(X)`

`X = pad_sequences(X)`

`print(X)`

`embed_dim = 128`

`lstm_out = 196`

`def createmodel():`
    
    `model = Sequential()`
    
    `model.add(Embedding(max_fatures, embed_dim,input_length = X.shape[1]))`
    
    `model.add(SpatialDropout1D(0.4))`
    
    `model.add(LSTM(lstm_out, dropout=0.2, recurrent_dropout=0.2))`
    
    `model.add(Dense(2,activation='softmax'))`
   
    `model.compile(loss = 'categorical_crossentropy', optimizer='adam',metrics = ['accuracy'])`
   
    `return model`

`# print(model.summary())`

`labelencoder = LabelEncoder()`

`integer_encoded = labelencoder.fit_transform(data['sentiment'])`

`y = to_categorical(integer_encoded)`

`X_train, X_test, Y_train, Y_test = train_test_split(X,y, test_size = 0.33, random_state = 42)`

`print(X_train.shape,Y_train.shape)`

`print(X_test.shape,Y_test.shape)`

`batch_size = 32`

`model = createmodel()`

`model.fit(X_train, Y_train, epochs = 5, batch_size=batch_size, verbose = 2)`

`model.save('sentiment_model.h5')`

`score,acc = model.evaluate(X_test,Y_test,verbose=2,batch_size=batch_size)`

`print(score)`

`print(acc)`

`#loading model`

`model = load_model('sentiment_model.h5')`

**Output:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP5/Documentation/sentiment_Source%20code_%20Output.PNG)

**Task 1:**

Save the data model and load the model, predict the sentiment type of the text (positive, negative or neutral)

_Code:_

`from keras.models import load_model`

`from keras_preprocessing.sequence import pad_sequences`

`from keras_preprocessing.text import Tokenizer`

`import numpy as np`

`model = load_model('sentiment_model.h5')`

`test_data = ["A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump"]`

`max_features = 200`

`tokenizer = Tokenizer(num_words=max_features, split=' ')`

`tokenizer.fit_on_texts(test_data)`

`X = tokenizer.texts_to_sequences(test_data)`

`max_len = 28`

`X = pad_sequences(X, maxlen=max_len)`

`class_names = ['positive', 'negative']`

`preds = model.predict(X)`

`print(preds)`

`classes = model.predict_classes(X)`

`print(classes)`

`print(class_names[classes[0]])`


_Output:_

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP5/Documentation/Task%201%20Output.PNG)

**Task 2:**

_Code:_

Grid Search is a hyperparameter optimizing technique. It tunes the data.
consider the batch sizes and epochs, Show the best of grid params.

`!pip install tensorboardcolab`

`import numpy as np # linear algebra`

`import pandas as pd # data processing, CSV file I/O (e.g. pd.read_csv)`

`from keras.wrappers.scikit_learn import KerasClassifier`

`from sklearn.feature_extraction.text import CountVectorizer`

`from keras.preprocessing.text import Tokenizer`

`from keras.preprocessing.sequence import pad_sequences`

`from keras.models import Sequential`

`from keras.layers import Dense, Embedding, LSTM, SpatialDropout1D`

`from sklearn.model_selection import train_test_split, GridSearchCV`

`from keras.utils.np_utils import to_categorical`

`from keras import backend as K`

`import re`

`from tensorboardcolab import *`

`tbc = TensorBoardColab()`

`from sklearn.preprocessing import LabelEncoder`

`data = pd.read_csv('Sentiment.csv')`

`# Keeping only the neccessary columns`

`data = data[['text','sentiment']]`

`data = data[data.sentiment != 'Neutral']`

`data = data[data.sentiment != "Neutral"]`

`data['text'] = data['text'].apply(lambda x: x.lower())`

`data['text'] = data['text'].apply((lambda x: re.sub('[^a-zA-z0-9\s]', '', x)))`

`print(data[data['sentiment'] == 'Positive'].size)`

`print(data[data['sentiment'] == 'Negative'].size)`

`for idx, row in data.iterrows():`

    `row[0] = row[0].replace('rt', ' ')`

`max_fatures = 2000`

`tokenizer = Tokenizer(num_words=max_fatures, split=' ')`

`tokenizer.fit_on_texts(data['text'].values)`

`X = tokenizer.texts_to_sequences(data['text'].values)`

`print(X)`

`X = pad_sequences(X)`

`print(X)`

`embed_dim = 128`

`lstm_out = 196`

`def createmodel():`

    `model = Sequential()`

    `model.add(Embedding(max_fatures, embed_dim,input_length = X.shape[1]))`

    `model.add(SpatialDropout1D(0.4))`

    `model.add(LSTM(lstm_out, dropout=0.2, recurrent_dropout=0.2))`

    `model.add(Dense(2,activation='softmax'))`

    `model.compile(loss = 'categorical_crossentropy', optimizer='adam',metrics = ['accuracy'])`

    `return model`

`#print(model.summary())`

`labelencoder = LabelEncoder()`

`integer_encoded = labelencoder.fit_transform(data['sentiment'])`

`#print(data['sentiment'])`

`y = to_categorical(integer_encoded)`

`#print(y)`

`X_train, X_test, Y_train, Y_test = train_test_split(X,y, test_size = 0.33, random_state = 42)`

`print(X_train.shape,Y_train.shape)`

`print(X_test.shape,Y_test.shape)`

`#model = createmodel()`

`model = KerasClassifier(build_fn=createmodel,verbose=0)`

`model.fit(X_train,Y_train,epochs=5,validation_data=(X_test, Y_test),callbacks=[TensorBoardColabCallback(tbc)])`

`batch_size= [10, 20]`

`epochs = [1, 2]`

`param_grid= {'batch_size':batch_size, 'epochs':epochs}`

`grid = GridSearchCV(estimator=model, param_grid=param_grid, n_jobs=1)`

`grid_result= grid.fit(X_train, Y_train)`

`#summarize results`

`print("Best: %f using %s" % (grid_result.best_score_, grid_result.best_params_))`


_Output:_

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP5/Documentation/Task%202%20Output.PNG)


**Bonus: TensorFlow graph visualize Loss and accuracy**

_Output:_

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP5/Documentation/Task%202%20loss%20output.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP5/Documentation/Task2-accuracy%20output.PNG)



**Task 3:**

_Code:_

Text classification uisng spam dataset

`!pip install tensorboardcolab`

`import numpy as np # linear algebra`

`import pandas as pd # data processing, CSV file I/O (e.g. pd.read_csv)`

`from sklearn.feature_extraction.text import CountVectorizer`

`from keras.preprocessing.text import Tokenizer`

`from keras.preprocessing.sequence import pad_sequences`

`from keras.models import Sequential`

`from keras.layers import Dense, Embedding, LSTM, SpatialDropout1D`

`from sklearn.model_selection import train_test_split`

`from keras.utils.np_utils import to_categorical`

`import re`

`from tensorboardcolab import *`

`tbc = TensorBoardColab()`

`data = pd.read_csv('spam.csv',encoding='latin-1')`

`# Keeping only the neccessary columns`

`data = data[['v2','v1']]`

`#data = data[data.sentiment != 'Neutral']`

`#data = data[data.sentiment != "Neutral"]`

`data['v2'] = data['v2'].apply(lambda x: x.lower())`

`data['v2'] = data['v2'].apply((lambda x: re.sub('[^a-zA-z0-9\s]', '', x)))`

`#print(data[data['sentiment'] == 'Positive'].size)`

`#print(data[data['sentiment'] == 'Negative'].size)`

`for idx, row in data.iterrows():`

    `row[0] = row[0].replace('rt', ' ')`

`max_fatures = 2000`

`tokenizer = Tokenizer(num_words=max_fatures, split=' ')`

`tokenizer.fit_on_texts(data['v2'].values)`

`X = tokenizer.texts_to_sequences(data['v2'].values)`

`print(X)`

`X = pad_sequences(X)`

`print(X)`

`embed_dim = 128`

`from sklearn.preprocessing import LabelEncoder`

`lstm_out = 196`

`def createmodel():`

    `model = Sequential()`

    `model.add(Embedding(max_fatures, embed_dim,input_length = X.shape[1]))`

    `model.add(SpatialDropout1D(0.4))`

    `model.add(LSTM(lstm_out, dropout=0.2, recurrent_dropout=0.2))`

    `model.add(Dense(2,activation='softmax'))`

    `model.compile(loss = 'categorical_crossentropy', optimizer='adam',metrics = ['accuracy'])`

    `return model`

`# print(model.summary())`


`labelencoder = LabelEncoder()`

`integer_encoded = labelencoder.fit_transform(data['v1'])`

`y = to_categorical(integer_encoded)`

`X_train, X_test, Y_train, Y_test = train_test_split(X,y, test_size = 0.33, random_state = 42)`

`print(X_train.shape,Y_train.shape)`

`print(X_test.shape,Y_test.shape)`

`batch_size = 32`

`model = createmodel()`

`model.fit(X_train, Y_train, epochs = 5, batch_size=batch_size, verbose = 2,callbacks=[TensorBoardColabCallback(tbc)])`

`score,acc = model.evaluate(X_test,Y_test,verbose=2,batch_size=batch_size)`

`from keras.models import load_model`

`model.save('spam_model.h5')`

`print(score)`

`print(acc)`


_Output:_

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP5/Documentation/Task%203%20output.PNG)

**Bonus: TensorFlow graph visualize Loss and accuracy**

_Output:_

![]( https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP5/Documentation/Task%203%20loss%20output.jpeg)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/Module%202%20DL-ICP5/Documentation/Task%203%20accuracy%20output.jpeg)

**Reference:**

•https://medium.com/the-theory-of-everything/understanding-activation-functions-in-neural-networks-9491262884e0

•https://towardsdatascience.com/lstm-by-example-using-tensorflow-feb0c1968537

•https://medium.com/@erikhallstrm/hello-world-rnn-83cd7105b767

•https://towardsdatascience.com/exploring-activation-functions-for-neural-networks-73498da59b02

•https://medium.com/lingvo-masino/introduction-to-recurrent-neural-network-d77a3fe2c56c

•http://colah.github.io/posts/2015-08-Understanding-LSTMs/

•https://www.slideshare.net/ashraybhandare/deep-learning-cnn-and-rnn?qid=0f39b4da-a290-4e9e-9d31-ed21816598e3&v=&b=&from_search=27

•https://medium.freecodecamp.org/how-to-become-a-data-scientist-2d829fa33aba

•https://machinelearningmastery.com/truncated-backpropagation-through-time-in-keras/

•https://stats.stackexchange.com/questions/270546/how-does-keras-embedding-layer-work

•https://medium.com/explore-artificial-intelligence/an-introduction-to-recurrent-neural-networks-72c97bf0912

•https://medium.com/datadriveninvestor/how-do-lstm-networks-solve-the-problem-of-vanishing-gradients-a6784971a577
