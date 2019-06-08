# **Module-1 : ICP2**

**List of Tasks : **

1. Conversion of students weight lb's to kilograms using lists and its comprehensions, get the input form the user

2. Delete every second character in a given string and display the output

3. Word count of a given text or a file.

**Features:**

Install pycharm and python 

**Usecase: Car rental app**

* open the given source code for car rental app in pycharm and go through python class files are given.

* Run the car rental app and will prompts the user to answer the below questions

* it asks for user information like name, driver's license ?

* what type of car they want to rent?

* How many days they wanted to rent the car?

* Total amount to pay?

**Code Snippets for the given tasks:**

### 1. Conversion of students weight lb's to kilograms using lists and its comprehensions, get the input form the user.

* Lists gives the control to store the data and do manipulations like sort, index, reverse/delete, update.

* Loops(for/while loop/nested loop) are useful when there is data to do iterations.

write a logic to convert the weights from lb's to kilograms and store them in a list.

* Prompting the user to enter a number of students

* Ask the user to enter weights in lb's -> append the weights  and store them in a list

* now in while loop, I have written the code for conversion

* After conversion store them and display in a list

`stdCount = int(input("Enter number of students = "))`
`stdWgtInLb =[]`
`for x in range(stdCount):`
    `stdWgtInLb.append(int(input("enter weigth for student :")))`
`print(stdWgtInLb);`
`stdWgtInKg = []`
`i = 0`
`while i < stdWgtInLb.__len__():`
    `wt = int(stdWgtInLb[i]/2.205)`
    `#wt =  "{: .2f}".format(wt)`
   `# print(wt)`
    `stdWgtInKg.append(wt)`
    `i += 1`
`print(stdWgtInKg) ` 

Output:

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP2/Documentation/Student_weights%20_op.PNG)

2.  Delete every second character in a given string and display the output

* Create a function with logic for deleting every second character in a string and give the function name as ' string_alternative

* Call the function in main class to execute the logic

 
`def string_alternative(t):`
 `str1= str[::2]`
 `print(str1)`

`str = "python and deep learning programming class"`

`def main():`
  `string_alternative(str)`
`main()`

Output:

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP2/Documentation/alternate_characters_op.PNG)


3.  Word count of a given text or a file.

* Create a file and load the text.

* Initialize a word counter.

* now read every line in the text

* In for loop, the word is added to dictionary and  detected more than once it adds up a number and updates the word list in dictionaries.

`FILE_NAME = 'task3.txt'`

`wordCounter = {}`

`with open(FILE_NAME,'r') as fh:`
  `for line in fh:`
    `# Replacing punctuation characters. Making the string to lower.`
    `# The split will spit the line into a list.`
    `word_list = line.replace(',','').replace('\'','').replace('.','').lower().split()`
    `for word in word_list:`
      `# Adding  the word into the wordCounter dictionary.`
      `if word not in wordCounter:`
        `wordCounter[word] = 1`
      `else:`
        `# if the word is already in the dictionary update its count.`
        `wordCounter[word] = wordCounter[word] + 1`

`print('{:15}{:3}'.format('Word','Count'))`
`print('-' * 18)`

`# printing the words and its occurrence.`
`for  (word,occurance)  in wordCounter.items(): `
  `print('{:15}{:3}'.format(word,occurance))`

Output:

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP2/Documentation/WordCount_op.PNG)

