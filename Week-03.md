### Goal of the week:

Word of the week: **exception** (and probably null as well)
1. Learn how to write good unit tests
2. Some more problem solving

### Errors

Here are the list of errors that we commonly encounter. Note that if these are not mentioned in your lectures
or practical worksheet, then these are not assessable. Also, you'll eventually memorise these by yourself 
because you'll see them again and again. I don't like it when students memorise things in my class, 
and this really is just about giving names to things that you've seen, or will see.

* Syntax errors
    - when you type the wrong thing in the editor and Eclipse catches it, i.e. it won't compile
    - examples: missing brackets, mispelling 
    - good indentation is a good way to catch missing brackets
* Runtime errors or exceptions
    - will briefly explain exception in class
    - examples: divide by 0, array out of bounds, null pointer exception
* Logical errors
    - think about the inputs you get
 
### Pre and post condition

Writing a function is like writing a contract. Precondition is what we require the function caller to satisfy,
while postcondition is what we promise to deliver at the end of the function. 

### Making good test cases

My approach:
* always start with a standard case where the answer is easy to figure out
* what happens if there is no answer, e.g. find all even integers in an array, but there is none 
* what happens if you have a funny/wrong input, e.g. an empty array
* think of inputs that WON'T give an answer, e.g. if we write a program to find the maximum value in an array, then 
  what if all the entries are the same? what about square root of a negative number?
* think about harder corner cases (there is a proper definition of corner case and edge case, but I don't think you need
that for COMP1010). 
* troll test (e.g. 17 vs seventeen)