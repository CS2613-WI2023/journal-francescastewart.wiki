# 🐍 A Summary of Python 🐍 

## Syntax & Semantics 📝 
[<img width="674" alt="Screen Shot 2023-01-23 at 10 02 21 AM" src="https://user-images.githubusercontent.com/114447265/214059123-3fe2cccb-5a39-4bad-b8e2-9e1b13ee2bdf.png">](https://medium.com/better-ai/10-python-programming-jokes-that-will-make-you-lol-4549c7ae0b17) <br />
There aren't many "rules" in Python other than the basics. This gives you a lot of 'free range' or 'independance' to do whatever you want with the language. Python is simple and easy to use. When reading it, the syntax is very similar to English. <br />
### Rules
The following are some features of python syntax that are unique to the language:
1. You don't need to use brackets or semi-colons within a function or method. 
2. Unlike other languages, indentation matters! Normally indenting is just used to make code more readable, but in python the indentation changes how the code functions. If you indent improperly, you will get errors.
3. To run a program, you need to include the following somewhere in your code: 
```python 
if __name__ == '__main__': 
```
4. Variable names assign the data type to themselves. For example, the code below will automatically save itself as a type String.
```python 
name = "Fran" 
``` 
5. Comments are started with the # symbol
6. Python can be executed directly in the terminal window. <br />
<br />
### Strings
Strings in python can be surrounded by single quotes or double quotes. For example, 'CS2613' and "CS2613" are both strings that hold the same value. [Multiline strings can be added by using 3 quotation marks (double or single).](https://www.w3schools.com/python/python_strings.asp) You can use single quotes as well as double because there is not a char or character data type in python. A character is just a string with one element. Like lists or arrays, you can get the value at any character of a string by using indexing.
```python
x = "Welcome to UNB!"
print(x[0])
```
The example above would print "W". You can also use negative indexing with strings, or a enter a range:
```python
x = "Welcome to UNB!"
y = x[-1]
z = x[11:-1]
```
y would be equal to "!" and z would be equal to "UNB!" in the sample above.<br />
[Strings can be modified using methods.](https://www.w3schools.com/python/python_strings_modify.asp) Here are a list of just a few methods:
*replace(x,y) ---> replaces instances of the first parameter with the second one
*split(x) ---> splits the string into a list of sub-strings. If parameter(x in this case) is left empty it will split at any whitespace.
*upper() and lower() ---> changes the case of the string
*strip() ---> removes whitespace from beginning & end of string<br />
*find()
*index()
*title()
Strings can be added or concatenated by using a + symbol. However, you cannot concatenate a string and another data type. You must either cast the other data type as a string with the str() method, use the format method, or separate the string and datatype with a comma
```python
roomNumber = 414
txt1 = "My class is in room " + str(roomNumber)
txt2 = "My class is in room {}".format(roomNumber)
txt3 = "My class is in room",roomNumber
```
You can also format a number data type into a string by using format. If you wanting to return a floating point number with two decimal places, you just have to use '%.2f'%xxx where xxx is your floating point number.


## Data Structures 📦 
[<img width="500" alt="Screen Shot 2023-01-23 at 9 50 00 AM" src="https://user-images.githubusercontent.com/114447265/214056143-a042870e-e902-456b-9b9d-2f0066c6f576.png">](https://medium.com/better-ai/10-python-programming-jokes-that-will-make-you-lol-4549c7ae0b17)<br />
My favourite part about python has to be how easy it is to work with data structures. Lists and Dictionaries come with built in functions to add, remove, update, and sort your data. These functionalities save lots of time. Python has 4 data structures: Tuples, Lists, Dictionaries, and Sets. I will be discussing Lists & Dictionaries in depth because I think they are the most unique to python.
### Sets & Tuples
[Sets](https://www.w3schools.com/python/python_sets.asp) are unordered (as in they do not have an index) and uneditable. You cannot change items existing in the set, but you can add and remove elements from the set.<br />
[Tuples](https://www.w3schools.com/python/python_tuples.asp) are ordered and unchangeable. You cannot add, remove, or edit items in a tuple once it is created. If you want to edit a tuple, you must convert it into a list first.<br/>
### Lists
Lists are used to store multiple values in a single variable. Lists can contain duplicate values, are ordered, and are indexed. In python, lists are defined as <class 'list'>
You can either initialize a list with values or create an empty list. Lists can hold values of any data type and can even hold
different data types in the same list.
```python
myList =[]
mySecondList = ["Hello", "World"]
crazyList = [3, "a", True, False, 123.55, "Hello!"]
```
To add an item, use the append(value) function or insert(index, value).
```python
myList.append(2)
mySecondList.append("!")
myList.insert(0,3) 
```
To remove an item, use the remove() function, writing the value of the element you'd like to remove.
```python
mySecondList.remove("World")
```
To get the length of a list, use the len() function
```python
size = len(myList)
```
To access a value of an element of a list, you can call the list name with the index in square brackets. Just like strings, you can access elements in a list using negative indexing.
```python
fruits = ["berry", "banana", "apple", "orange"]
fruit1 = fruits[0] #returns berry
fruit2 = fruits[-1] #returns orange

#We can also use the indexing to change values of an element
fruits[0] = "mango"
```
List Comprehension is another neat feature of python. It is a shorter way to copy the data from one list to another. In the following example, part A does the exact same as part b.
```python
#Part A
for food in fruits
    if "b" in food
        bFoods.append(fruit)
#Part B
bFoods = [food for food in fruits if "b" in food]
```
### Dictionaries
Dictionaries store data in pairs. There is a key and a value for each spot in the dictionary. The key is a unique identification (meaning you cannot have duplicate key values)for each element in the dictionary. The values in a dictionary can be any data type. For example, you can have a string, integer, float, or even list as the value to a key in a dictionary! Python recognizes dictionaries as type <class 'dict'> To initialize a dictionary, follow the syntax = {key1 : value1, key2 : value2} Here is an example of dictionary:
```python
#Initializing a dictionary with values
myCar = {"model" : "Sonata", "brand" : "Hyundai", "year" : 2015, "kilometers" : 160000}

#Initializing an empty dictionary:
myDictionary = {}

#Using dict() constructor:
thisDictionary = dict("Country" = "Canada", "City" = "Fredericton")
```
Just like lists, there are built in functions to access and change values in dictionaries. Here are some examples:
```python
#To determine the length of a dictionary, use the len() function.
length = len(myCar)

#To get the value of a dictionary, you can either access it at the key or use the get method.
model = myCar["model"]
#or
model = myCar.get("model")

#You can get either the keys or values of a function by using keys() or values() functions, which both return a list.
car = myCar.keys()
fransCar = myCar.values()
```
Editing and adding keys/values to the dictionary are done the same way.
```python
#You can change a value by using it's key name
myCar["model"] = "Elantra"
myCar["color"] = "grey"

#Or you can use update() to change the dictionary.
myCar.update({"model":"Elantra"})
myCar.update({"transmission" : "automatic"})
```
To delete an item in a dictionary, you can use either the pop() or del() functions. The method popitem() removes the last element in the dictionary whereas pop(keyname) and del(keyname) remove the specified element. To delete all elements in a dictionary, use the clear() function.
```python
myCar.pop("transmission")
myCar.del("model")
myCar.popitem()
myCar.clear()
```
## Supported Paradigms 🔬 
Python is extremely versatile. You can basically use python for anything. There are no restrictions. Just a few examples of real world applications of python are [math, finance, web development, data science, and AI.](https://www.futurelearn.com/info/blog/what-is-python-used-for)
### Object-Oriented Programming in Python
In python you have the option of using OO but you don't have to use it (unlike Java and C++).
In python you can
* Create classes
* Use classes to create objects
* Use inheritance to relate classes to each-other
<br />All classes can be defined by using the keyword class, the name of your class, and a semi colon. You must define the initial state of your class by defining the __init__() method. Variables initialized inside this method are called [instance attributes](https://realpython.com/python3-object-oriented-programming/). Methods defined inside the class are called instance methods. You can make child classes that extend or override information from the parent class (inheritance). To initialize the child class, pass the parent class as a parameter. The following is an example of how we can use OO in python to create a pet shelter.
```python3
class Animal:
    def __init__(self):
        self.name = name
        self.age = age
        self.arrivalDate = arrivalDate

    def __str__(self):
        return "{} is {} years old and has been at the shelter since {}.".format(self.name, self.age, self.arrivalDate)

    def speak():
        return "hello"

class Cat(Animal):
    def __init__(self):
        super().__init__(self, name, age, arrivalDate)
        self.breed = breed
        self.meow = meow

    def speak(self):
        return self.meow

    def __str__(self):
        return super().__str__(self) + "{} is a cat.".format(self.name)

class Dog(Animal):
    def __init__(self):
        super().__init__(self, name, age, arrivalDate)
        self.breed = breed
        self.bark = bark

    def speak(self):
        return self.bark

    def __str__(self):
        return super().__str__(self) + "{} is a dog.".format(self.name)
```
### Structured Programming
Python supports structured programming by having conditionals(if-else statements) and loops(both while and for).
One cool structure is being able to search or loop through a data structure by using the values, not just the index. 
```python
#Using "in" keyword for selecting values
x= "b"
if x in "University":
    return true
else:
    return false

#Using "in" keyword to select each value in a structure
sentence = ["This", "is", "an", "example"]
for words in sentence:
    print(word)
```
[Since python follows sequence, decision, and repetition, it follows the structural programming paradigm.](http://facweb.cs.depaul.edu/sjost/it211/documents/structured.htm)
### Functional Programming
Python has partial support for functional programming. To be a functional programming language you have to be able to
[take a function in as a parameter and return a function to the caller](https://realpython.com/python-functional-programming/#what-is-functional-programming). You can even define anonymous functions using the lambda keyword!
## Under-the-hood 🚗 
Python is an open-source language.
### How does it run?
**Complied or Interpreted?**
Short answer, both. The long answer is that the compilation part of the language is kept hidden so most people assume python is only interpreted. [Python code is compiled into byte code when we execute our program, then it is converted using a python virtual machine](https://www.geeksforgeeks.org/python-compiled-or-interpreted/). <br />
### How does it manage?
[Python manages memory by using a heap that is managed by the interpreter with help of a 'Python Memory Manager' that allocates memory dynamically.](https://docs.python.org/3/c-api/memory.html#:~:text=Memory%20management%20in%20Python%20involves,by%20the%20Python%20memory%20manager.) The user has no control over managing the heap, even if they try to reference structures within it. Python also has a ['garbage collection'](https://rushter.com/blog/python-garbage-collector/).


## Final Thoughts & References 🤔 
Overall I think python is a fantastic language to learn. It really simplifies the tedious parts of coding which makes it easier to solve more complex problems. There really isn't a limit to what you can use python for as it is a very versatile language. I think it is a great beginner language as it was really easy to learn by myself using online resources. The only 'con' I can think of is that, for a beginner, the lack of rules may be a bit intimidating as there is no baseline to start. I noticed when doing Q1 for our python assignment that I spent way too long on it only because I didn't know where to start. But once you get more familiar with the language, it is definitely a lot more fun than other languages. <br />
<br /> The following are references for the coding examples:
[Lists](https://www.programiz.com/python-programming/methods/list/index), [More List information](https://www.w3schools.com/python/python_lists_add.asp) , [Dictionaries](https://www.w3schools.com/python/python_dictionaries.asp)<br />
