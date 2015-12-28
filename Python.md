**NOTE**
This is a very simple Python documentation which I have created for a quick refresh. Few points are written keeping in mind, a JS or Java developer, but it can be used by anyone irrespective of programming background.

# BASICS
 A simple 'Hellow World' Program.
* Create a file with ".py" extension and open the file
* print("Hellow World")
* python filename.py
* "Hellow World" is printed

The statement in python does not need to be ended with ';'. Even if we add them, we do not get any errors though.

## PRINT statement
The print statement always prints the statement in the next line.
Example:
```
print("Hellow")
print("World")
Hellow
World
```
But if we want the statements to be printed in the same line, then we do it as follows:
```
print("Hellow ",end="")
print("World")
Hellow World
```

Now end = "" will attach the next print statement into the same line. So 
```
print("Hellow ",end='')
print("World")
print("Hi")
Hellow World
Hi
```		
end=""	works only for python3 so make sure to run it with python3 command

##Interractive shell
Giving the command "python3" or "python" allows us to enter the interractive shell of python. So if we quickly want to check some syntax or semantics,expressions,etc  then rather than creating a file, writing the code and running it, we can simply run the command in the shell.
	
Python represents string as single quotes, "avishek" in interractive shell will display 'avishek'

##Variables
Variables are flexible (loosely typed) in Python like Javascript. But its NOT defined with keyword "var". So, 
```
num = "one"
num = 1
```
is valid here where the value of num is eventually 1

BUT unlike Javascript or Java, adding string with other data type will throw an error. 
Example:
```
x = "one"
y = 1
print(x+y)	will here give an error.
```
So the proper way would be to perform some proper typecasting. So we can improve the above statement as 
print(x+str(y))

##Numbers
Numbers works like Javascript in Python. Simple operations like +, -, *, / and % works as usual. Exponential is performed by using * *, eg 2**3 gives 8. Operations involving integers and floatings will always result in float, eg. 2+2.333=4.333. Operations with multiple operators follow the simple rule of BODMAS. Other Math operations can be used directly, like pow(2,3) = 8. abs(-2.22) = 2.22. round(1.2) = 1 #in (python3), 1.0 in python. round(1.6) = 2

	If we want full list of mathematical functions then we need to import math module.
	import math
	math.sqrt(9) = 3.0
	math.ceil(3.3) = 4
	math.floor(3.3) = 3

	Like wise, we can do type casting too as follows:
	int(1.22) = 1
	float(1) = 1.0
	float("1") = 1.0
	int("1.22") //gives error because the number inside the string is float

	Random: To use random, we need to import a module called "random".
	random.random():	generates random number between 0 and 1
	random.randint(x,y) generates random number between x and y 

##*Strings (sequence of characters)
Understand the concept of STRING like the words of wisdom from King Solomon, it will be of great help since same concept can be used in List manipulation.

We know that string is a sequence of characters. But like in Javascript, string also acts an array of characters.	
So s = 'avishek' is a string and it is also an array of characters. Hence
```
s[0] = 'a'
s[1] = 'v'
.
.
s[len(s)-1] = 'k'
```
So here we see that to fetch the last element of the string we are using the expression s[len(s)-1], but in Python, this is made easier by the concept of NEGATIVE indexing. Now s[-1] will give us the last element. Hence
```
s[-1] = 'k'
s[-2] = 'e'
.
.
s[-len(s)] = 'a'
```
So till here the concept is simple, postive index from 0 to len(s)-1 will give us characters from the start and negative index from -1 to len(s) will give us characters from the end.

###SLICING
The concept of slicing is very important in python. Having a good concept of slicing will give us lot of power over string and list manupulation. We can get a particular substring of the string, reverse a string or its substring, .. etc etc. So understanding this part is very import.

Syntax:
```
string_name(start:end:step) 
```
Here start and end are indices and step represents how many step to jump. All of them being an integer.

* *Rule1: In any case, the character denoted by start is INCLUDED and character denoted by end is NOT INCLUDED 

Lets consider a string with its index:

```
		a 	v 	i 	s 	h 	e 	k
		0	1	2	3	4	5	6
```

The default value of step is 1.
Lets understand the concept clearly from example:

s[0:3] = ?

Here the start index is 0 so it starts from character 'a'. The end index is 3, and it ends up in character 's'. But by Rule 1,  we do not include 's', hence the result of the above expression is 'avi'. Like wise,

s[1:4] = 'vis'

s[3:6] = 'she'

s[-4:-1] = ?

Here, -4 denotes 4th element from last which is 's' and -1 denotes 1st element from the last which is 'k', so this expression plucks out the substring from 's' to 'k' without including 'k' (Rule 1), hence it gives 'she'

s[-1:-4] = ?

What should this give us? -1 gives us the last element 'k' and -4 gives us the 4th last element which is 's'. 'k' is the starting character whereas 's' is the ending character. So if we start travelling from 'k' towards forward direction then we do not any characters because the string ends. So there is no chance to travel from 'k' in the forward direction and reach 's'. Hence this expression will give us empty character ''. Therefore, s[-1:-4] = ' '

Now the concept of Negative steps pops in. What if we give the step as -1? Giving the step as -1 will move towards reverse/backward direction, hence from 'k' to 's'. So it will pluck substring from 'k' to 's' and including 's' by Rule1. Hence s[-1:-4:-1] = 'keh'

###Rule 2(Rule of Defaults)

The default value of step is always 1. 

When the step is +ve, the default value of start = 0 and end is length of the string.

When the step is -ve, the default of start is -1 and the end is "a step ahead of first element", meaning it will include the first element. NOT ZERO

If Rule 1 and Rule 2 is kept in mind, we can have a good reasoning for every slicing.

Examples and Explanations
```
1. s[::]
step = 1
start = 0
end = len(s) = 7
result = 'avishek'

2. s[:3]
step = 1
start = 0
end = 3
result = 'avi'	

3. s[3:]
step = 1
start = 3
end = len(s) = 7
result = 'shek'	

4. s[::-1]
step = -1
start = len(s)-1 = 6
end = 0
result = 'kehsiva'

5. s[1::-1]	
step = -1
start = 1
end = ahead of start
result = 'va'

6. s[:3:-1]	
step = -1
start = len(s)-1 = 6
end = 3
result = keh
```
Finding the index of a character or sub string
s.index('a') = 0 
if 'a' is not present, it returns an error.

Repeating a string by multiplication
s = 'avishek'
s * 2 #avishekavishek
s ** 2 # does NOT work and throws error

There are many APIs of string which we need and which we will know once we start working with Strings.

##Booleans	
There are two types of boolean data types. They are True and False. True is denoted by 1 and False is denoted by 0. Hence mathematical operations can be performed on them. Eg:
```
True + 2 = 3
True * 2 = 2
True / 2 = 0.5
True % 2 = True	in python3 and 1 in python
```
Same for False (False % 2 = False). 

The 'null' is represented by 'None' in python

So these are the data types. Now lets look at few data structures:

##List
List is analogous to array in Javascript that can take any type of data types. Eg:list = ["one","two",3,"four",5,"six"]

We can perform similar slice operations that we performed in string. len(list) = 6 #gives the length of the list

Concatenation
```
a = [1,2,3]
b = ['one','two','three']
a+b gives me [1, 2, 3, 'one', 'two', 'three']
FYI in Javascript we get "1,2,3one,two,three" which is a string
```

We can also create list within another list as follows:
```
list = [0,1,2,['one','two'],3,4]
list[3] = ['one', 'two']
list[3][1] = 'two'
```
Like in string, we can also perform multiplication, eg:
```
list = [1,2]
list = list * 3
here list = [1, 2, 1, 2, 1, 2]
```
list.sort() sorts the list in ascending order and list.sort(reverse=True) sorts the list in descending order. It even sorts the list with strings.

##Dictionaries
Dictionary is analogous to object of Javascript.	
```
dict = {'name':'Avishek','sal':222.33}
dict['name'] gives me 'Avishek'
```
##Tuples
Tuple is very much similar to List. Except for the fact that Tuple is an immutable object, meaning every time we change a tuple, a new copy of it is created. So its little less efficient as compared to list. We add data into tuple with parenthesis. t = (1,2,3,4,5)

All other operations are same as that of list.


## Checking if the elements are present in data structure
One thing that differs in Python and other programming language is that, if the element is not present in list, dictionaries, strings etc then it throws an error.

Eg.
```
 s = 'avishek'
 s.index('i')	gives me 2
 s.index('j') 	does not give me -1 BUT it gives me an error.
```

 So before fetching the value, its important to check if the value exists in the data structure.
 And the best way to check is the use of "in". 
 Eg. 	
```
'i' in s  	True 		
'j' in s 	False
```
Likewise, we can search for a key in dictionary or value in a list using "in"	


##PRINT
Just like C and C++, we can format the output of the print method. Formatting could be another huge topic but as of now, we just need to remember that Python supports format change. 

Eg.
```
sal = 1342.1432
name = 'Wella'
print('Name = %s and salary = %.2f' % (name,sal)) 
```

Output:
Name = Wella and salary = 1342.14

##Fetching INPUT from terminal
The input entered is always considered as a String. So to fetch int or float, we need to typecast them.
```
s = input() # String
n = int(input()) #integer
f = float(input()) #float
```
We can also add some text as follows:
```	
age = int(input("Enter your age: "))
```
##MAKING DECISIONS
###Binary operators (Relational Operators): 
```
>	<	>=	<=	!=	==	
```
###Logical Operators (Boolean Operators):
* And operator is represented by 		'and'
* OR operator is represented by 		'or'
* NOT operator is represented by 		'not'

###Increment operators:
```
count = 1
count+=1 	which is same as count = count + 1
count-=1	which is same as count = count - 1	
```

###IF statement:

The IF statement in python is as follows:
```
if relational_expression:
	#statement
```
###ELSE statement:
The ELSE statement in python is as follows:
```
if relational_expression:
	#statement1
else:
	#statement3
	#statement4	
```

###IF ELSE LADDER
```
if relational_expression:
	#statements
elif relational_expression:
	#statements
elif relational_expression:
	#statements
else:
	#statements	
```

###LOOPS
	
While loops
```
	while relation_expression:
		#statements
```
**continue** and break **statements** are used as any other programming languages

###For loops
We can use for loops to iterate through list (also strings), tuples, dictionaries and files. Lets see them one by one in detail.

**List**

Iterating through the list and iterating through the string is the same. Lets assume one list --> list = ['apple','orange','guava','liches','oranges']

* a. Just to fetch the elements of the list, we do it as follows:
```
for element in list:
     print(element)
```
* b. Fetching elements along with index
```
for index in range(0,len(list),1):
	print(index)
	print(list[index])
```
The first para is start, the second param is end and the third parameter is incrementor. Here we can partially iterate the list or keep different incrementor to skip elements etc.

* c. Shortcut of fetching elements with index
```
for index in range(len(list)):
	print(index)
	print(list[index])	
```
* d. Iterating in reverse direction
```
arr = [11,22,33,44,55]
for index in range(len(arr)-1,-1,-1):
	print(arr[index])
```
** We can iterate through the strings in the similar way.Tuples can also be iterated in the same way as list.

**Dictionaries**
We can iterate through the dictionaries to get both the key and value.

```
person = {
	'name':'Avishek',
	'age':28,
	'salary':234.223,
	'school':'North Point'
}

for key in person:
	print(key)
	print(person[key])	
```
	
**Files**
```	
for line in open('filename with extension'):
	print(line,end="")					
```
			

#FILE HANDLING

* 1. Check if the file exists or not
```
import os.path
filenameWithPath = '/home/avishek/Desktop/python/list1.py'
isfile = os.path.isfile(filenameWithPath)
print(isfile) #True or False
```

* 2. Write data into the file

First we need to open the file with either 'w' write mode or 'a' append mode. If we open the file in 'w' mode then if the file is not present then a new file will be created and if the file is already present, then it overwrites the content of the existing file. So we need to be careful as the old file data can be lost. But if we open the file in 'a' mode and if the file exists, then the content gets appended. If file does not exists then we can do nothing.

```
filename = 'filename.ext'
outputFile = open(filename,mode) #mode = 'a' or 'w'
outputFile.write('some content')
outputFile.write('some other content')
```
* 3. Reading data from the file

We need to open the file in 'r' read mode now.

Using **While loop:**
```
	inputFile = open('filename.ext','r')
	line = inputFile.readline()
	while(line): #until line is not empty
	print(line)
	line = inputFile.readline()
```
Using **For loop:**
```
for line in open('filename with extension'): #no read mode required
	print(line,end="")
```
#DATA STRUCTURE
##ITERATORS
###LIST
```
	for element in [11,22,33]:
		print(element)	
```

In the above loop, at low level, an iterator is generated that first points to the first element and then it moves to the next element of the list and so on. Now lets explicitly create the iterator to iterate through the list.
```
	list = [11,22,33,44]					
	iterator = iter(list) #we create an iterator 
	print(iterator.__next__()) #prints the 11
	print(next(iterator)) # prints 22, this is the simpler way to print using external function 'next'
```
###DICTIONARIES
```
	dict = {
		'name':'avishek',
		'school':'St Jospeh',
		'city':'Bangalore'
	}
	iterator = iter(dict)
	print(iterator.__next__())
	print(next(iterator))
```

##LIST COMPREHENSIONS
In list comprehensions, we skip the traditional way of manipulating list(array) but we adopt a short way provided by Python. Eg.

list = [1,2,3,4,5]. Say we want to add 5 to every element of the list, then we normally do it as follows:
```
	for index in range(len(list)):
		list[index] = list[index]+5
	print(list)	
```
But these process can be done in very short way in python as follows:
```
list = [element + 5 for element in list] #gives us the desired result
```
The statement before 'for' performs the required operation on each element. 

Likewise, say we want to convert every element of the list to uppercase.
```
	words = ['hellow','sir','how','are','you']
	words = [word.upper() for word in words]
	print(words) #converts all words to Uppercase
```
Similarly, fetching only the even elements from the list.
```
	list = range(1,100) #generates a list from 1 to 99 in python
	#python3 its list = list(range(1,100))
	list = [element for element in list if element % 2 == 0]
	print(list) #fetches us all the even elements
```
Say we have a sentence, we want to create a list of objects, where each object will contain word and length of the word.
```
	sentence = "Hellow how are things at your end"
	words = sentence.split(' ')
	[{word,len(word)}for word in words]
```
**So looking through all the above examples, we can say that if we want to perform any operations on the element of the list, we do them before 'for' loop, but if we want to add any conditions to select elements then we do it after 'for' loop.**


#FUNCTIONS
Function in Python is created by using 'def' keyword.
	
Prototype:
```
	def funtion_name(param_1,param_2,..,param_N):
		#statements and operations
		return 'some_value'
```
We cannot have different functions with same name. So **function overloading** is not supported here. Doing so will overwrite the old function with the latest written function. Like in Javascript, we can assign function to a 
variable and use that variable as a function.
```
	def factorial(num):
		#some logic
		return 'some_value'

	fact = factorial
	fact(3) #gives factorial of 3	
```
###Anonymous function:
A function without any name is called Anonymous function. It basically means some **lambda** function. Lets see a function that returns a square of a number.
```
	def square(number):
		return number * number
```
The anonymous function of this function can be written as follows:
```	
	sq = lambda x:x*x
	print(sq(3))
	sum = lambda x,y:x+y
	print(sum(x+y))
```
here x means the parameter and x*x is the operation that is performed and returned. **Anonymous function can contain only ONE expression**.

##HIGHER ORDER FUNCTIONS
There are three higher order functions and they are 
* 1. map()
* 2. filter()
* 3. reduce()		

###1.map()
This function takes two arguments: the name of the function and the list. It applies this function to every element of the list as follows:
```
	def square(number):
		return number*number

	numbers = range(1,6)
	print(numbers)
	squaredNumbers = list(map(square,numbers))	
	print(squaredNumbers)
```
Another short way using anonymous function. 
```
map(lambda x:x**x,list)
```

###2. filter()
This function takes the first argument as function and the second argument as list. So the filter applies the function to all the elements of the list and returns only those elements that satisfies the function. So this **function must always return some boolean value** Eg.
```
	def even(number):
		if number % 2 == 0:
			return True
		else:
			return False

	numbers = list(range(1,10))			
	evenNumbers = list(filter(even,numbers))
	print(numbers)
	print(evenNumbers)
```
From the list, taking out only multiples of 3.
```
	list = range(1,100)
	filter(lambda x:x%3 == 0,list)
```
###3. reduce()
We need a functools library to use reduce function. This method takes every element of the list and applies them to the next element using the function that is specified. An example can make things clear.
```
	def sum(n1,n2):
		return n1+n2

	import functools
	numbers = list(range(0,8))	
	total = functools.reduce(sum,numbers)
	print numbers
	print("SUM: "+str(total))
```
##SCOPE	
The concept of scope is very simple and similar to other programming languages. A variable inside a function is local. A variable defined outside the function is global. A function that is defined inside another function has an access to its parent variables.
```
	def thrice(num):
		multiple = 3 #local variable
		def getThrice():
			return multiple * num
		return getThrice()

	number = 1 #global variable
```
Any variable inside a function is considered local by that function. So to get the value of global variable,we declare the variable inside function with 'global' keyword.

	Eg. global global_var_name

#MODULES
Modules are the libraries that we use. We use them by importing them. We can create user defined module too. We just need to create them and import them to use in our existing program.	

The name of the file needs to be kept same as that of name of the module. Example.
```
	filename: myMath.py
	def sum(x,y):
		return x + y

	In terminal or other files:
	import myMath
	print(sum(1,2))	#gives me 3
```

#Object Oriented Programming

##Class
* 1. The name of the class always starts with upper case (not a rule but a convention).
* 2. We need not define the attributes of the class explicitly. We can go ahead declaring the constructor of the class.
* 3. The constructor of the class is the special method with the name __init__()
* 4. The first parameter of the constructor or any other method of the class is 'self' always.
* 5. 'self' refers to the current instance of the class. Its same as 'this' in Java or Javascript.
```		
		class Person:
			def __init__(self,name,age):
				self.name = name
				self.age = age
		person = Person('Samir',33)
```
The attributes of the class Person is not explicitly defined but the 'self' in the constructor creates two attributes 'name' and 'age' which it initializes with the values passed in the constructor.

###to-string method
There is a special method called __str__() which is same as that of 'toString' method of Java. This method takes only one argument and that is 'self'. The returned value of this method is the one that is printed when we simply print the object.  Eg.(inside the above class)
```
		class Person:
			def __init__(self,name,age):
				self.name = name
				self.age = age

			def __str__(self):
				return self.name+':'+str(self.age)	
				
		person = Person('Samir',33)
		print(person) #Samir:33	is the output
```
So implementing the methods and attributes of the class is done as follows:
```
	class Person:
		def __init__(self,name,age):
			self.name = name
			self.age = age

		def __str__(this): #not necessary the name has to be 'self'
			return this.name+':'+str(this.age)	

		def getName(self):
			return self.name

		def getAge(self):
			return self.age		
 
	person = Person('Samir',33)
	print(person)
	print(person.getName())
	print(person.getAge())		
```
##INHERITENCE
Inheritence is used to implement 'is-a'	relationship. Eg, student 'is-a' person. employee 'is-a' person. Here we see that 'person' is a class which has some particular attributes and behaviour. Now student is a class which has the attributes of person and apart from that it also has its own attributes(like school,grades,courses etc). Likewise for employee(company,salary,etc).

So inheritence allows us to reuse the class 'person' for both student and employee. An example of inheritence is as follows:
```
	class Person:
		sex = 'Male'
		def __init__(self,name,age):
			self.name = name
			self.age = age

		def changeName(self,name):
			self.name = name	

		def __str__(self):
			return self.name+' - '+str(self.age)

	class Student(Person): #making Person as base class
		sex = 'Female'
		def __init__(self,name,age,school,standard):
			Person.__init__(self,name,age) #calling parent constructor				
			self.school = school
			self.standard = standard

		def __str__(self):
			return Person.__str__(self)+' - '+self.school+' - '+str(self.standard)

		def getCurrentSex(self):
			return self.sex	

		def getParentSex(self):
			return Person.sex #fetching parent attribute with the same name	

	student = Student('Avishek',18,'NP',12)			
	print(student)
	student.changeName('Bibek') #parent method is now a part of child
	print(student)
	print(student.getCurrentSex())
	print(student.getParentSex())  
```
Read the above code carefully as it contains all the informations required for inheriting parent class.

	
So we see that inheritence provides 'is-a' relationship. Likewise, we have 'has-a' relationship(which is not inheritence). So just providing basic information about this relationship to build programming concept.
```
	class Employee:
		def __init__(self,car):
			self.car = car
```
We see that the class Employee has a class called 'car'	so this is what is 'has-a' relationship.

#EXCEPTION HANDLING
Lets see few lines of code that throws exception.
```
	result = 100/0 #gives exception 
	infile = open('file_that_does_not_exists.txt','r') #gives exception
	arr[len(arr)] #gives another exception
```
The syntax of exception handling is as follows:
```
	try:
		#code to execute
	except:
		#The code to handle if exception occurs
		#possibly some messages
	finally:
		#The code to execute whether or not exception occurs or not
		#eg. closing of database connection
```
The 'finally' clause is optional, we can add them or ignore them. Example:1
```
	try:
		result = 1/0
	except:
		print('division by 0 not allowed')	

	Example:2	
	try:
		infile = open('some_blah_file.txt','r')
	except:
		print('Such file does not exists')	
	finally:	
		print('proceed to other stuff')
```	
We see that 'except' clause catches all kind of exception. But what if we want to catch particular exception and proceed accordingly
```
	try:
		result = 1/0
		#infile = open('some_blah_file.txt','r')
	except ZeroDivisionError:
		print('Division by Zero not possible')	
	except FileNotFoundError:
		print("File not found")	
	finally:	
		print('proceed to other stuff')
```		
Here we see that exception is caught and handled accordingly. Comment and uncomment one code and another to see the proper result.
	
##User defined exception:
We use a raise keyword to throw user defined exception.
```
	try:
		numerator = 2
		denominator = 0
		if denominator == 0:
			raise ZeroDivisionError()
	except:
		print("No possible to divide by 0")		
````