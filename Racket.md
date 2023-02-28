# 🏸 Summary of Racket 🏸 
[Racket is a modern version of Lisp and Scheme. It is used for scripting, CS education, and general-purpose programming.](https://exercism.org/tracks/racket) Racket is mostly known for its macro system which extends the syntax of Racket, and enables the user to create embedded and domain-specific languages. <br />
[![Screen Shot 2023-02-27 at 8 14 18 PM](https://user-images.githubusercontent.com/114447265/221720770-32c4bb25-60a8-47d2-806c-c0e4a7e119c0.png)](https://m.facebook.com/newubcconfessions/photos/8193when-youre-a-first-year-cpsc-student-and-people-ask-you-what-languages-youre/1720823007935985/)
## Syntax and Semantics 🖌️ 
[![Screen Shot 2023-02-27 at 8 28 01 PM](https://user-images.githubusercontent.com/114447265/221720692-fd66f19c-eba5-42dd-b027-1de3341b60c9.png)](https://www.reddit.com/r/ProgrammerHumor/comments/9ocqiw/lisp_is_ugly_and_confusing/)
### Lambda
You can use lambda to create anonymous functions. You can also assign a function to a variable name.
### Equality
Since Racket is a functional language, equality is called in a format different to other languages. For example:
```Racket
;For numbers use =
(= 3 3.0) ;=> #t
(< 1 2) ; => #t
(> 1 2) ; => #f

;eq? does a pointer comparison. There is also eqv? which supports the comparison 
;of number and character data types,
;and equal? which supports comparisons for
;data structures(Strings, lists, pairs, vectors, etc).
(eq? 'yes 'yes); => #t
(eq? 'Fran 'Ally) => #f
(eq? 3 3) ; => #t
(eq? 3 3.0) ; => #f watch out!
``
### Flow
**BOOLEANS**<br />
#t is true and #f is false. <br/>

**CONDITIONALS** <br />
;If statements only execute one argument if true and one if false. In conditionals, 
;if #f is not returned it goes through the true argument. 
;Cond has a series of boolean evaluations to select a result.
```racket
(if #t
  This is true
  This is false)

(cond [(> 2 2) (error "wrong")]
      [(< 2 2) (error "also wrong")]
      [else 'ok]) 
```
**ITERATION** <br/>
One thing that frustrated me the most with Racket was that making my own recursion method was easier than attempting to use the built in iteration methods. "While loops" can be made by using tail recursion, and "for loops" are predefined. For-loops support iteration over sequences. Here is an example of a recursion "loop" I did in my assignment.
```racket
(define (looplist i n)
     (cond [(> i n)'()]
     [else (cons i (looplist (+ i 1) n))]
     ))
```
## Data Structures 🗃️  
The following table shows the data structures racket offers. Each have their own purpose, and one maybe better than another in certain circumstances.
[![Screen Shot 2023-02-27 at 8 34 49 PM](https://user-images.githubusercontent.com/114447265/221721504-8903fd3c-9225-4fe9-ba9b-b31821a2a150.png)](https://beautifulracket.com/explainer/data-structures.html)<br />
I will be discussing lists and pairs the most as I have the most experience with them in our assignments.
### Pairs
To create a pair, we use the cons constructor. The values of a pair can be obtained by using car to get the first index, and cdr to get the second. Pairs are immutable.
```racket
(cons 1 2)
(cons '(1 2) '(3 4))

(car(cons 1 2)) ; will result in 1
(cdr(cons 1 2)) ; will result in 2
```
### Lists
Lists are a linked-list data structure, made of pairs and end with null. You can still use cons/car/cdr with lists, but they work differently. To create a list, just use the list keyword or use a quote. 
```racket
(list 2 4 6)
'(1 2 3)
(define x (list 3 6 9))

(car(x)) ;=> 3
(cdr(x)) ;=> '(6 9)
;Lists also have their own functions to extract parts of a list
(first x); => 3
(rest x); => '(6 9)

;Adding items to a list
(cons 1 x); => (1 3 6 9)
(append '(2 3) '(9 10)); => '(2 3 9 10)
```
Lists also have lots of predefined functions
 * map
 * filter
 * count
 * take
 * drop
 * member  _(Checks if an item is in a list, returns either #f or the list from the element found to the end)_
 * foldl  _(Similar to map, returns the values in a way determined by the procedure called)_
 * foldr
 * For more list functions, [click here](https://docs.racket-lang.org/reference/pairs.html) <br />
Here is a sample of these functions/data structures being used in my assignment
```racket
(define (common-elements candidates)
  (define (parse-thru can restcan)
    (filter (lambda (x) (member x can)) restcan))
  (foldl parse-thru (car candidates) (cdr candidates)))

(define (rainbow a)
  (map (lambda (color)
         (colorize a color))
         (list "red" "orange" "yellow" "green" "blue" "purple")))
```
## Programming Paradigms 💻 
[Racket supports multiple paradigms](https://github.com/topics/racket-lang) 
* Functional Programming
* Object-Oriented Programming
* Functional Reactive Programming
* Language Oriented Programming <br/>
### Functional Programming
[<img width="285" alt="Screen Shot 2023-02-28 at 11 05 58 AM" src="https://user-images.githubusercontent.com/114447265/221893844-96c24a2f-3ede-43ab-8155-4f299f799644.png">](https://www.reddit.com/r/scala/comments/1n8m9w/xkcd_functional/)


[A paradigm known as "functional programming" avoids modifying state and mutating data by modelling everything as the outcome of a function.](https://www.freecodecamp.org/news/functional-reactive-programming-frp-imperative-vs-declarative-vs-reactive-style-84878272c77f/) [For students with little to no programming experience, Racket treats functions, variables, and numbers in a fashion that is extremely comparable to math, which makes understanding program behaviour easier.](https://bootstrapworld.org/blog/software/FunctionalLanguages.shtml#:~:text=Racket%20is%20what%20is%20called,little%20to%20no%20programming%20background.)
### Object Orientation
Racket supports OO programming, however it is rarely used as it counter-acts the functional programming of Racket. Functions get tucked away inside data structures. Since Racket relies heavily on functional programming, OO is not often practiced.
### Functional Reactive Programming
[Functional Reactive Programming is the combination of functional and reactive paradigms. This means Racket is reacting to data using the functional paradigm. Functional Reactive Programming changes how you build your projects and the way you think about your projects.](https://www.freecodecamp.org/news/functional-reactive-programming-frp-imperative-vs-declarative-vs-reactive-style-84878272c77f/)Racket has its own documentation describing how to use functional reactive programming, and it can be found [here](https://docs.racket-lang.org/kinda-ferpy/index.html).

### Language-Oriented Programming
[Language-oriented programming when the language itself is a building block with the same purpose as objects and modules.](https://en.wikipedia.org/wiki/Language-oriented_programming) The programmer has the ability to create one or more domain-specific languages, and solves the problem using those languages. Racket uses this with its powerful macros and parsing libraries.

## Under-the-hood 🚚 
The Racket BC Runtime system is implemented in C. Racket is compiled and has its own runtime system. [Racket uses both malloc and has a garbage collection.](https://docs.racket-lang.org/inside/im_memoryalloc.html#:~:text=Garbage%20collection%20can%20occur%20during,Types%20never%20trigger%20a%20collection.) Different places manage allocation separately.  [Supports higher-order software contracts and safe gradual typing.](https://racket-lang.org/#:~:text=Racket%20is%20the%20first%20language,tools%20to%20harden%20their%20software.&text=Racket%20comes%20with%20support%20for%20major%20editors.) 

## Final Thoughts and References 💭 
[<img width="500" alt="Screen Shot 2023-02-28 at 11 09 06 AM" src="https://user-images.githubusercontent.com/114447265/221894652-6c01973c-748e-4495-bfb9-d14516c4fb35.png">](http://www.quickmeme.com/meme/3r462p)

Racket is not popular for commercial software development, so it is not essential for a career in coding. There were not as many resources for Racket compared to Python and Javascript, which made learning the language and writing this journal entry challenging. Since there are many other languages that are more simple and practical, I don't see the point in researching Racket any further. The assignments were fun because it wasn't syntax I was used to, which made for an interesting challenge. There was much more problem solving/trial and error compared to other blocks in this class. Overall, Racket has been a big racket (pun intended). <br />

**References**<br />
[Coding examples](https://learnxinyminutes.com/docs/racket/)