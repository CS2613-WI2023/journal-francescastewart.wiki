# 🏸 Summary of Racket 🏸 
[![Screen Shot 2023-02-27 at 8 14 18 PM](https://user-images.githubusercontent.com/114447265/221720770-32c4bb25-60a8-47d2-806c-c0e4a7e119c0.png)](https://m.facebook.com/newubcconfessions/photos/8193when-youre-a-first-year-cpsc-student-and-people-ask-you-what-languages-youre/1720823007935985/)


## Syntax and Semantics 🖌️ 
[![Screen Shot 2023-02-27 at 8 28 01 PM](https://user-images.githubusercontent.com/114447265/221720692-fd66f19c-eba5-42dd-b027-1de3341b60c9.png)](https://www.reddit.com/r/ProgrammerHumor/comments/9ocqiw/lisp_is_ugly_and_confusing/)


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

(cons 1 x); => (1 3 6 9)

```
## Programming Paradigms 💻 
## Under-the-hood 🚚 
## Final Thoughts and References 💭 
Racket is not popular for commercial software development, so it is not essential for a career in coding. Since there are many other languages that are more simple and practical, I don't see the point of researching Racket any further.