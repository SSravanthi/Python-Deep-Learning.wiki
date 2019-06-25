# **Module 1 - ICP7**

Problem Statement:

1. Extract the following web URL text using BeautifulSoup
https://en.wikipedia.org/wiki/Google

2. Save it in input.txt

3. Apply the following on the text and show output:
a. Tokenization
b. POS
c. Stemming
d. Lemmatization 
e. Trigram
f. Named Entity Recognition

4. Change the classifier in the given code to
a. KNeighborsClassifierand see how accuracy changes
b. change the tfidf vectorizer to use bigram and see how the accuracy changes TfidfVectorizer(ngram_range=(1,2))
c. Put argument stop_words='english'and see how accuracy changes


Code snippets and output

Task1: 

From the given url it fetches the data and tokens is assigned to each word. From the tokenizer, we are doing parts of speech (POS) to the data, then we are doing named entity recognition on the data, similarly we are grouping the data to trigrams.
We have used porter stemmer to do stemming on the data and lemmatization is taking best fir word.

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP7/Documentation/Named%20entity%20recog%20and%20trigrams.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP7/Documentation/Stemming%20and%20lemmatization.PNG)

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP7/Documentation/Kneighbourclassifier.PNG)

**Reference:**

* https://github.com/wade12/WikiScraper/blob/master/

* http://www.w3resource.com/python-exercises/

* https://www.learnpython.org/