## Data Structures and Libraries  :blue_book:
In Matlab, everything  is a matrix. A one dimensional array? That's a 1xN matrix! Strings? Don't you mean string arrays? As such, it doesn't inherently support many of the commonly used data structures such as Array Lists or Linked Lists. These however, can be implemented using a series of functions and classes if one so desires. Here's a great resource for getting started with creating your own linked list implementation with Matlab: [Click here](https://www.mathworks.com/help/matlab/matlab_oop/example-implementing-linked-lists.html)

## Syntax and Semantics  :pencil2:
Matlab, being a dynamically typed language, though is it capable of strong typing, is very easy to get started with. All it takes is a single line of code to get "Hello World" printed to the console: ```disp("Hello World")```. No need to worry about classes or a main method to execute bits of code, though functions are available and are a core part of what makes Matlab useful. Though you don't need to worry about indenting, and semicolons are not required at the end of each line (more on that later), you do need to make sure that statements such as if-else blocks and for loops are terminated with an "end" statement. Semicolons in Matlab are used to suppress the output of a line of code. So, if we wanted to assign a variable, let's say:
 ```
x = 5;
______
Output: 
`Blank`
```
Whereas when we exclude the semicolon, the output gets printed to the terminal like so:
```
x = 5
______
Output:
x = 
    5
````
We can also see that for this variable, it's printing as a number since the 5 is not surrounded by quotation marks, which it would be if it was a string for instance. One other important thing to note is that in Matlab, all variables are matrices. So when we call: ```x = 5;```, x is actually a 1x1 matrix of integers rather than a single integer. This can catch newcomers to the language off guard and create confusion, but it makes sense when you realize that Matlab is primarily a numeric computing tool, that can be leveraged to create intricate graphs and models.

## Supported Paradigms  :computer:

Matlab being the language that it is is clearly focused on functional and logical programming, although it is capable of supporting procedural and object oriented programming with a bit of work. Matlab is also pass by value always, more information can be found [here](https://www.mathworks.com/help/matlab/matlab_prog/avoid-unnecessary-copies-of-data.html) to avoid unnecessary copies of data which can come up in the pass by value instance. 

## Under the hood  :car:

While Matlab doesn't provide much in the way of memory management tactics, they are very transparent about how memory allocation works in their software. For example, when you create a matrix A, and then make a copy of it B using ```B=A```, Matlab doesn't yet allocate a new matrix block of memory and instead stores a reference to A. It only allocates the new block of memory if one or the other is altered in some way, thus potentially saving space. When you initially assign a matrix to a variable, MATLAB allocates a contiguous block of memory and stores the array data in that block. More information can be found [here](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html)

## Pros v.s Cons :thumbsup: :thumbsdown:
| Pros | Cons |
| ---- | ---- |
| Very easy to learn for both beginners and experienced programmers | Paid for premium licenses |
| Has fantastic documentation and historical precedent| Doesn't support many common data structures |
| Very quick to prototype algorithms | Not a very efficient language |
