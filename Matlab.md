# 🧪 Summary of Matlab 🧪  
Matlab is a language popularized by engineers and scientists because of its mathematical capabilities. Matlab is most powerful when analyzing and visualizing data, and does this in a user-friendly environment. It has an extensive list of libraries written by scientists and engineers. <br/>
[![matlabmeme2](https://user-images.githubusercontent.com/114447265/228384133-aa7f2661-8c56-4723-b374-ca13c5e4dba2.jpeg)](https://www.meme-arsenal.com/en/create/meme/1562731)
## Syntax & Semantics 📄 
### Variables
[In Matlab every variable is either an array or a matrix.](https://www.tutorialspoint.com/matlab/matlab_variables.htm) You do not have to assign a data type to a variable. If an expression returns a result but is not assigned to a variable, Matlab will automatically assign the answer to a variable named 'ans'.
```matlab
x = 5;
y = x + 5;
x + y % this will make ans = 15
a = 1; b = 2 ; c = a + b ; %this is valid, you can have multiple assignments on the same line.
```
The following is a table of commonly used an helpful operators:<br />
[<img width="634" alt="Screen Shot 2023-03-28 at 10 54 03 PM" src="https://user-images.githubusercontent.com/114447265/228406111-157477a4-d18d-44fa-b1bb-93d241d92ab8.png">](https://www.tutorialspoint.com/matlab/matlab_syntax.htm)
[<img width="639" alt="Screen Shot 2023-03-28 at 10 52 15 PM" src="https://user-images.githubusercontent.com/114447265/228405890-0e2b9b93-89e0-46c7-aa1d-9b816654983e.png">](https://www.tutorialspoint.com/matlab/matlab_syntax.htm)
### Functions
Matlab has an arsenal of functions. This makes using Matlab SO much easier. The hard part is finding the correct function to use. Here are a list of some functions that I used in my assignment:<br />
* plot() _plots the arguments onto a graph_
* pie() _creates a piechart_
* pdist() _calculates the distance between a pair of points_
* abs() _gets the absolute value of its argument
* max() 
* min()
* polyfit(x, y, n) _returns the coefficients for a polynomial p(x) of degree n that is a best fit (in a least-squares sense) for the data in y_<br />
* mode() _finds most frequent value in a categorical array or double array_

### Loops & Decisions
Matlab has if, else, else-if, and switch statements for decision making and for and while loops for iteration.
Here is an example of both an if-statement and a loop from my assignment. Here I am reading the row/column of a matrix to separate x and y values.
```Matlab
for i = 1:n
    for j = 1:m
        if j == 1
            x = [x ; (M(i,j))];
        else
            y = [y ; (M(i,j))];
        end
    end
end
``` 
### Comparisons
You can either use the & | ~ symbols for boolean comparisons, or Matlab provides equivalent and() or() not() functions.<br/>
[<img width="310" alt="Screen Shot 2023-03-28 at 11 08 02 PM" src="https://user-images.githubusercontent.com/114447265/228407998-8f62d318-c69e-4b60-ab1e-0becf613e212.png">](http://www.ece.northwestern.edu/local-apps/matlabhelp/techdoc/ref/logicaloperators_01.html#:~:text=Logical%20Operators%2C%20Element%2Dwise%20%26%20%7C%20~%20(MATLAB%20Functions)&text=The%20symbols%20%26%20%2C%20%7C%20%2C%20and,representing%20logical%20true%20(%20T%20).)
## Data Structures 🧬 
[![matlabmeme3](https://user-images.githubusercontent.com/114447265/228384297-1f51c88b-3434-4647-b60b-e645b8bab8a9.jpeg)](https://9gag.com/tag/matlab/fresh)<br />
[Matlab is an array-based programming language](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html) which allows for easy manipulation of arrays. All variables of all data types in MATLAB are multidimensional arrays. A vector is a one-dimensional array and a matrix is a two-dimensional array. The most used data structures in Matlab are structure arrays, matrices, and vectors. An odd feature of Matlab arrays is that they start at index 1 instead of 0 like most languages.
<br />
To read a portion of a matrix, use the ':' symbol, to add to an existing matrix, use the ';' symbol:
```matlab
curve1x = [x(6:25)];
curve1x = [curve1x ; x(1:5)];
```
The size(M) method returns a pair of numbers to represent the # of rows and columns in the matrix.
```matlab
[n,m]= size(M);
```

## Supported Paradigms 🔬 
Matlab is a multi-paradigm programming language and supports the following:
* Functional Programming
* Imperative Programming
* Object Oriented Programming
* Procedural Programming
## Under-the-hood 🏎️ 
[Matlab is a scripting language](https://spie.org/samples/TT111.pdf)[that is interpreted](https://www.mathworks.com/matlabcentral/answers/358105-is-matlab-a-compiler#:~:text=No%2C%20Matlab%20is%20not%20a,base%20of%20what%20is%20executed.) and executed by the Matlab interpreter. It interfaces with programs written in other languages, [including C, C++, Java, and FORTRAN.](https://www.tutorialspoint.com/matlab/matlab_overview.htm) When allocating space in memory for variables, [Matlab does have a garbage collector and uses a Java Native Interface to do so. But until the Java wrapper object is deleted, the resources allocated in Matlab Runtime are also not deleted.](https://www.mathworks.com/help/compiler_sdk/java/managing-native-resources.html)
## Final Thoughts & References 🧑‍🔬 
[![matlabmeme](https://user-images.githubusercontent.com/114447265/228385472-d3973159-b8c5-4af2-b1cb-1d8a8beb2f9d.jpeg)](https://www.facebook.com/matlabshitposts/)<br/>
Matlab's simplicity makes it easy to pick up and would be a great first programming language. Compared to other languages, reading files and extracting their data in Matlab is a breeze! Some downfalls about Matlab that I noticed was that there were very little resources online. There were plenty of forms that explained problems/algorithms, but it was hard to find basic syntax questions or tutorials. Thankfully, the [Matlab website](https://www.mathworks.com/products/matlab.html) has plenty of documentation. Overall I did enjoy Matlab and see myself using it again.<br />
References<br />
[Matlab - MATHWORKS](https://www.mathworks.com/help/matlab/ref/polyfit.html)<br />
[TutorialsPoint](https://www.tutorialspoint.com/matlab/matlab_loops.htm)

