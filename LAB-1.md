# **CS5590 0002/PYTHON LAB -1**


# **Team Members**
***

* Naveena Madepally - 21
* Sravanthi Somalaraju- 36
* Thoshitha Movva – 26

***

# **Introduction**

This lab report is about the Python basic topics like dictionaries, tuples, sets, lists and OOPS concepts along with machine learning concepts such as Supervised classifications (Naïve Bayes, SVM ,KNN), Regression models like Linear Regression and Multiple Regression, Unsupervised (K-Means Clustering).

# **Objective**

To create exposure of the Python basic concepts like Lists, Tuples, Dictionary, String operations, Sets, Object Oriented Programming is the main goal of this lab work. So we are performing the below tasks by using above concepts.

* Create a dictionary with (key , value) pairs as names and subject with list of tuples as input data.

* Finding the longest substring without repeating characters for a given input string by user.

* Create an Airline Booking Reservation System by using Object Oriented Programming – Classes, Inheritance Concepts.

* Creating a Multiple Regression on the chosen data set and also evaluating its accuracy using RSME and R2.

* Performing the exploratory data analysis on the chosen data set.

* Applying the classification algorithms - Naive Bayes, SVM and KNN on the chosen dataset.

* Applying the K- Means on the chosen data set and also visualizing the clusters by using sea born.

* Evaluating the silhouette score for the same data set.


### Task 1: Creating a dictionary with Key,Value pairs as names and subject with List of tuples.

### Approach:

* First consider the list of tuples as input data .

* Then initialize an empty dictionary.

* After do a for loop through each item for the list.

* Now check if the given key value has already present in the dictionary. 

* So, if it exists then append the current value to that key.

* Otherwise, if that key does not exist in the dictionary then add the new key value pair to the dictionary.

* Similarly do loop through each key,value pair in the dictionary and finally print the output in dictionaries.

### Workflow
 
### Output
 
### Task 2: Finding the longest sub string without repeating the characters for the given string.

### Approach

* First consider an input string prompted by user.

* Then, initialize two strings one to store current substring (longest_till_now) and other to store longest substring (longestoverall).

* Later, initialize the set ( se=set() ) to check the repeating characters.

* After that loop through the each character in the string and add that to the set and also to the current substring, if the character is not present in the set.

* If that character is already exists in the set then empty the set and the current substring.

* After adding those characters to the current substring, check that the length of current the substring is greater than the length of the longest substring. 
* If it is greater,  then update the value of the longest substring to the current substring.

* Finally print the length of the longest substring and the length value.

### Workflow
 
### Output
 




### Task 3: Creating an Airline Booking Reservation System.

### Approach

For an airline booking reservation system, we have created Five Classes “Flight”, “Person”, “Passenger”, “Employee” and “Ticket”. Then we have also used “Multiple Inheritance” to Create “Passenger” and “Employee” Classes. Basically we had inherited the “Person Class” from Flight, then Passenger class and Employee Classes are inherited from Person by creating instances for Flight, Passenger, Employee and Ticket.

### Workflow

**Flight Class:** To display the Flight details.
 
**Person Class:** Inherited from the Flight class.
 

**Employee Class:** Inherited from Person Class in the Employee class as we are displaying the travel details of the Employee using “get_tavel_details_employee” method.
 
**Passenger Class:** Inherited from Person (Inherited from Flight class - Multiple Inheritance). In the Passenger class we displayed the details of the passenger using method “get_travel_details_passenger”.
Using method “get_travelling_details” we displayed the passengers in a particular Flight. To do this we have used the dictionary to store the details of the flight and passenger names. We considered Flight_ID as key and Passenger names as values.
 


**Ticket Class:** It is inherited from passenger class. Here we are displaying the ticket details of the passenger using “get_boarding_pass” method.
 
Next, we have created instances for the Flight, Passenger, Ticket, Employee then called the required methods to display the results which are shown in the final output.
 
Output

Displaying the Flight details using method “get_flight_details” method in Flight Class.
 
Displaying the Passenger details using “get_passenger_details” method in Passenger Class Here we have considered the Passenger “passport_number” as a private data member
 
Displaying list of passengers on a Flight using “get_travelling_passangers” method
 
Displaying the Employee details using “get_details_details” method in Employee Class Here we considered Employee SNN as a private data member
 
Displaying the Boarding pass using “get_boarding_pass_details” in Ticket Class
 











### Task 4: Creating a Multiple Regression on the “Heart.csv” dataset and evaluating the model using RMSE and R2.

### Workflow of EDA:
 
### Regression:

 
### Output of EDA:
 

### Output of RSME and R^2:
  



### Regression model plot:
 
By the above results we can say that, performance does improves with the EDA.




### Task 5: A. Performing an exploratory data analysis on the chosen data set.

### Approach:

* We have used “googleplaystore userreviews” dataset.

* Then we are finding if the data set has any missing or null values.

* We are eliminated the NAN Values.

* Then we are performing the Label Encoding.

* After that we had translated the text data using Count Vectorizer.

### Task 5: B. Applying the classification algorithms - Naive Bayes, SVM and KNN

### Approach:

* First we are splitting the data into train and test data using the train_test_split.

* Then we are creating the object, based on the required classifier. (Naive Bayes, KNN, SVM)

* Then we are training the model and so then to predict the output.

* After that we are compare our predicted output using an accuracy score.

### Workflow:

### Exploratory Data Analysis:
 

### Naive Bayes
 

### SVM
 
### KNN

 

### Output Naive Bayes:
 
### SVM




### KNN
 
From the above three classifiers, we get the accuracy Score for Naive Bayes is 0.55 and for SVM is 0.67 and for KNN is 0.73. So by comparing the results we conclude that KNN has better results than SVM and SVM classifiers gives the better result than Naïve Bayes.









### Task 6: A. Performing the K-Means and visualizing the clusters using sea born.

### Task 6: B. Evaluating the silhouette score.

### Approach:

* We have used the “heart.csv” data set.

* By pre-processing the data we are performing the k-means.

* So for K-means, the best K value is 2.

* Evaluating the Silhouette score.

### Workflow
 
 
### Output
 




### The best K value is 2
 

### Silhouette Score:
 

**Conclusion:**

From the above tasks, we have keen understanding on manipulation of lists, tuples, dictionaries, sets and OOPs concepts how do they applied in real time applications. By machine learning concepts, we are able to visualize the datasets like googleplaystore user reviews and heart and classify the which model fits to the dataset. 

**References:**

https://www.geeksforgeeks.org/python-programming-language/

https://www.tutorialspoint.com/python/python_dictionary.htm

