# **Module-1: ICP3**

# **Problem Statement /Given Tasks:**

1. Create an employee class and a fulltime employee class to perform the below actions:
    a. access the data elements of employee class, create a function for average salary

2. Perform Webscraping

3. Random number using numpy and replace the max number by 0

# **Configurations:**

* python interpreter

* pycharm

* download libraries numpy and beautifulsoup
 
# **Features:**

### **Task 1:**

Create an employee class with data members for count of employees and salaries.

with default constructor _init_ initialize the arguments self, name, family, salary, department.

write an average function for employee salary

write another class fulltime employee and call the main class employee to inherit the properties

print the number of employees and details, average salary.

**CODE:**

`# Employee class`

`class Employee:`

    `countEmployees = 0`

    `salaries = []`

    `#Default constructor function`

    `def __init__(self, name, family, salary, department):`

        `self.name = name`

        `self.family = family`

        `self.salary = salary`

        `self.department = department`


        `#appending salaries to the list`

        `Employee.salaries.append(self.salary)`

        `Employee.countEmployees = Employee.countEmployees + 1`


    `#Average salary of all employess`

    `def avgsalary(self, salaries):`

        `length = len(salaries)`

        `totalsalary = 0`

        `for salary in salaries:`

            `totalsalary = totalsalary + salary`

        `print("Average Salary = ", totalsalary/length)`



`#Full time Employee class`

`class FulltimeEmployee(Employee):`

    `empId = 0`

    `def __init__(self, empId, name, family, salary, department):`

        `self.empId = empId`

        `Employee.__init__(self, name, family, salary, department)`

        `FulltimeEmployee.empId = FulltimeEmployee.empId + 1`


`Employee1 = Employee("Sravanthi", "Somalaraju", 5000, "CSE")`

`Employee2 = Employee("Sudha", "Somalaraju", 8000, "ECE")`

`Employee3 = Employee("Bhanu", "Konduru", 8000, "MPharmcy")`

`FulltimeEmployee1 = FulltimeEmployee(1, "Sunil", "Varma", 10000, "ECE",)`

`FulltimeEmployee2 = FulltimeEmployee(2, "Sharath", "Somalaraju", 15000, "civil")`


`print("Employee1 Name is: ", Employee1.name)`

`print("Employee2 Name is: ", Employee2.name)`

`print("Employee3 Name is: ", Employee3.name)`

`print("Fulltime Employee1 Name is: ", FulltimeEmployee1.name)`

`print("Fulltime Employee2 Name is: ", FulltimeEmployee2.name)`

`# Access data member using FulltimeEmployee class`

`print("Number of Employees: ", Employee.countEmployees)`


`print("Fulltimeemployee id's:", FulltimeEmployee.empId)`

`FulltimeEmployee1.avgsalary(FulltimeEmployee.salaries)`



### **Output screenshot for employee details:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP3/Documentation/Employee%20details.PNG)


### **Task 2:**

Using beautifulsoup library we perform webscraping to a html page
To access the title, links and any data of a page using html tags and its attributes, we can store the data and manipulate the data.

**CODE:**

`import requests`

`from bs4 import BeautifulSoup`

`#getting the web content`

`html_doc = requests.get('https://en.wikipedia.org/wiki/Deep_learning')`

`#scrapping content using BeautifulSoup`

`soup = BeautifulSoup(html_doc.text, 'html.parser')`

`title = soup.title.string`

`links = []`

`for link in soup.find_all('a'):`

    `links.append(link.get('href'))`

`#write in a file`

`with open('webscraping.txt', 'w') as f:`

    `f.write("Title: " + title + "\n")`

    `f.write("Links: " + "\n")`

    `for link in links:`

        `f.write("Link: " + str(link) + "\n")`

`print("webscraping txt is created and data is stored")`


### **Output for webscraping:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP3/Documentation/webscraping.PNG)

### **Task 3:**

Using numpy library can be used to display the random numbers and it is also used to do arithmetic operations, logical operations, replace/reshape, matrix display, sort, index.

**CODE:**

`import numpy`

`from collections import Counter`

`frequent_list = []`

`array = numpy.random.randint(20, size=15)`

`print(array)`

`frequent = Counter(array)`

`print(frequent)`

`#to find the max key occuranace out of key,value`

`print("Most frequent items")`

`for key,value in frequent.items():`

    `if value == max(frequent.values()):`

        `print(key)`

`#replacing the maximum number in an array`

`replace = numpy.where(array == numpy.amax(array), 0, array)`

`print('Replacing Max No. by 0:', replace)`

### **Output for random number and replace max number by 0:**

![](https://github.com/SSravanthi/Python-Deep-Learning/blob/master/ICP3/Documentation/numpy.PNG)
