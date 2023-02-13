# ☕ Summary of JavaScript ☕ 
**Why study JavaScript?** Programming on the web is one of the most important skills you can have as a developer. There are lots of careers in web development. You can use JavaScript for front-end or back-end programming as it is so versatile.  <br />
[![Screen Shot 2023-01-30 at 7 58 44 PM](https://user-images.githubusercontent.com/114447265/215623963-23481be6-9703-4d5a-861f-e67f133a1549.png)](https://javascript.plainenglish.io/10-javascript-memes-to-lighten-up-your-day-a0372e01ab23)

## Syntax & Semantics ✍️ 
Javascript has a lot of the same syntax rules as Java:
* All lines must end in a ";"
* Methods and classes need to be held inside "{}" brackets <br />
* Conditionals and loops have the same syntax as Java

But JavaScript also has new rules: <br />
* variables or _"binding"_ values begin with the "let" keyword
* console.log() writes output to a terminal or other output device
* when creating a class, you must include the constructor() method. <br />

### Classes and Objects


Most data types in JavaScript are objects (other than primitive data types like integer and float numbers). An object is a collection of values. 
You can initialize an object by writing property:value inside {} brackets.
```javascript'
let student = {firstName:"Fran", lastName:"Stewart", age:19, program:"SWE"}
```
If you are familiar with Python, we can see the similarities of declaring an Object in JavaScript and declaring a Dictionary in Python.<br />

[A class in JavaScript is a template for a JavaScript Object.](https://www.w3schools.com/js/js_class_intro.asp) A class is **not** an Object. You can create methods in classes, the most common being mutator and accessor methods.
```javascript
class Vehicle{
    //Every class requires a constructor method where you define the class' attributes
    constructor(numWheels, transmission){
        this.numWheels = numWheels;
        this.transmission = transmission;
     }
    //You can make other methods within the class

    //Example of accessor method
    isAutomatic(){
        return transmission;
    }
    
    //Example of mutator method
    editWheels(x){
        this.numWheels = x;
    }
}
```
### File I/O
Node JS provides a module called fs for file handling. [Here are the methods from fs:](https://geekflare.com/handling-files-in-javascript/)
* **fs.open()** this takes two parameters, the file path and mode (like reading or writing). If you are in read mode and the file path entered doesn't exist an error will pop up.
* **fs.appendFile()** adds content to end of the file.
* **fs.writeFile()** used to write content to a file.
* **fs.readFile()** used to read whats inside a file.<br />
In my assignment I use the **fs.readFileSync()** method. This method reads all the content synchronously. After it read the content I stored it in a String variable using the toString() method.
```javascript
//Sample code from my JS assignment Q3
function convert(language, abberviated) {
    const fs = require('fs');
    let convertedLanguage = "";
    let file = fs.readFileSync('/Users/franniestewart/Desktop/CS2613/As2Q3/javascript-assignment-q3-francescastewart/LanguageOptions.txt').toString();  
    let lines = file.split("\n");
    for (let i = 0; i < lines.length; i++){
        //In here I converted the abbreviation to the full word and vise-versa.
    }
    return convertedLanguage;
}
```
### Booleans
[![Screen Shot 2023-01-30 at 8 01 10 PM](https://user-images.githubusercontent.com/114447265/215624311-51828c70-d41b-4c17-ab83-4358c074892b.png)](https://javascript.plainenglish.io/10-javascript-memes-to-lighten-up-your-day-a0372e01ab23)<br />
[One unique thing about JavaScript is the equals comparison.](https://www.scaler.com/topics/javascript/difference-between-double-equals-and-triple-equals-in-javascript/) There are two equals expressions, == and ===. The first expression is called loose equality (==). Loose equality does a conversion of the datatype before the comparison. For example, this means 0==false in JavaScript. The second expression is called strict equality (===). Strict equality does not do a type conversion, so it compares the datatypes and the values of the operands.
### Strings
 Back tic quotes (``) or template literals can span lines and embed other data types in a string. When you write ${} inside back tic quotes, the value inside will be converted to a string. <br />
```javascript
let sentence = `The product of 9x9 is ${9*9}`;
```
There are lots of methods that can be applied to Strings. Here are some examples: <br />
* You can use the **typeof()** operator for the program to return the datatype of the item being called
* The **substring()** method can be used to take a substring of the original string
* To get the character at an index of a String, you can use the **charAt()** method
## Data Structures 🗳️ 
In JavaScript you can make Stacks, Queues, Hashmaps, Linked Lists, etc. However the only pre-defined data structures in JavaScript are Arrays, Maps, and Sets.
### Arrays
Arrays in JavaScript are similar to Java. There are no methods to add/remove/modify elements. To preform these actions you need to traverse the array using loops. 
```javascript
//Initalizing an array example
let arrayExample = [3, 6, 9];
//An example on how to add an element to an array
arrayExample[arrayExample.length]= 12;
```
To remove an element from an array, you would have to create a loop and copy all elements except the unwanted one to a new array.
### Sets
A set is a collection of unique values(a value can only be in the set once). To create a set, you pass an array to the set constructor.
```javascript
let setExample = new Set([1, 2, 3]);
```
Sets have built in methods add() and delete() to edit the set.
### Maps
Maps hold a key and a value.
```javascript
//An example on how to initialize a map
let mapExample = new Map([["a", 2], ["b", 4], ["c", 6]]);
```
You can add or edit elements in a map using the set() method. To remove elements, use the delete() method. Maps have other built in functions like has(), size, get(), and forEach().
## Supported Paradigms 🔬 
### Asynchronous Programming
There are multiple ways to pause execution in JavaScript. You can use setTimeout, async/await, and the sleep-promise package. I will be focusing on async/await & setTimeout functions. <br/>

The setTimeout() function delays the code you wrote and adds it to execute later as the rest of your program continues. Here is a sample of me using the setTimeout function in my JS assignment for Q2:
```javascript
function delay(time){
    return new Promise(resolve => setTimeout(resolve, time));
}

async function haircut(name, duration){
    console.log(`Starting to cut ${name}'s hair!`);
    await delay(duration);
    console.log(`${name} has received a brand-new haircut!`);
    return 1;
}
```
Only the code in the delay() function that I created is paused, the rest of my program will continue to run. <br />

JavaScript has an async/await keywords to use in functions. These functions work with values called promises. [A promise is a placeholder for a value that has not been determined yet at the time the promise is created.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) A promise has 3 states: _pending_(the initial state), _fulfilled_(if the operation was successful), and _rejected_(if the operation failed). <br />
Await and Async work hand in hand. You cannot use the await keyword unless it's in an async-function. Here is a simple example:
```javascript
async function example(){
    let promise = new Promise((resolve, reject) => {
    setTimeout(() => resolve("done!"), 1000)
  });

  let result = await promise; // wait until the promise resolves (*)

  alert(result); // "done!"
}
example();
```
You can also make async-methods in classes. Async functions will always return a Promise.
### Structured Programming
JavaScript supports structured programming by having conditional and iterative statements.<br />
If statements are contained in brackets and the following characters are used for comparison: 
* &&
* ||
* ==
* ===
* !=
* greater than, greater than or equal to
* less than, less than or equal to <br />
Like Python, with JavaScript's loops you can either iterate by index or a key value in an array or object. <br />
Here is an example of a comparison operation and a for loop from my JS assignment:
```javascript
function commonWords(original, translated){
    let incommon = false;
    for (let i=0; i<original.length; i++){
        for (let j=0; j<translated.length; j++){
            if (translated[j]==original[i]){
                incommon = true;
            }
        }
    }
    return incommon;
}
```

### Object- Oriented Programming
See examples of how to define a class in Syntax and Semantics. You can create inheritance between classes by using the extends keyword. Here is an example between a fruit and apple object.
```javascript
class Fruit{
    constructor(color){
        this.color = color;
    }
    toString(){
        return(`This is a ${this.color} fruit`);
    }
}

class Apple extends Fruit{
    constructor(variety, size, color){
        super(color);
        this.variety = variety;
        this.size = size;
    }
    toString(){
        return(`${super.toSting()} it is a ${this.variety} apple and is ${this.size} in size.`);
    }
}
```
Notice in this example that you can use the super() method to call methods from the parent class, and can overwrite methods in the parent class.

### Functional Programming
To be a functional language you have to be able to take a function as a parameter and return a function to a caller. JavaScript supports this therefore one of its paradigms is functional programming.

## Under-the-hood 🚚 
Javascript is an interpreted scripting language. Node JS dynamically allocates memory for programs when it is requested, and frees that memory once it is no longer needed. You are able to inspect memory usage by using the memoryUsage().heapUsed methods. [Here is an example:](https://www.valentinog.com/blog/node-usage/)
[![Screen Shot 2023-02-10 at 12 34 32 PM](https://user-images.githubusercontent.com/114447265/218145514-e7deefbf-66cc-44d7-8393-a9d3a93a0ec3.png)](https://www.valentinog.com/blog/node-usage/)


## Final Thoughts & References 🤔 
Overall I enjoyed coding with JavaScript. It was very fun and intuitive. I will say that even though implementing the asynchronous aspect was fairly easy once I looked at a few examples, it was a bit hard to understand the theory of promises. So far in this class I do think I enjoyed Python more than JavaScript. I am definitely interested in learning more about JavaScript and will continue to practice this language in my free time.
[![Screen Shot 2023-01-30 at 8 10 25 PM](https://user-images.githubusercontent.com/114447265/215625358-a1889572-0f96-48a7-9b38-d433ab41afd4.png))](https://dev.to/flatlogic/top-40-javascript-memes-we-love-programming-humor-d-52pn)
### References
[intro](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)<br />
[Async/Await programming example](https://javascript.info/async-await)<br />
[Under the hood aspects](https://www.javatpoint.com/javascript-vs-nodejs#:~:text=It%20is%20an%20interpreted%20scripting,side%20and%20server%2Dside%20development.)<br />
[Node JS Tutorial](https://www.w3schools.com/nodejs/)
[JavaScript Tutorial](https://www.w3schools.com/js/default.asp)