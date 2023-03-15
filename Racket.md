## Syntax and Semantics :sob:
* In Racket when we define functions or variables, we have to use brackets around these statements. The program is going to look like a series of these statements that will define the program, followed by more bracketed statements underneath that will call these functions. It is also noteworthy to state that comments in Racket can be used with a `;` before the comment and block comments can be used with `#| |#`. It's easiest to visualize this so let's look at the following example:
```
;AVG function: returns average of a list
(define (AVG lst)
    (/(SUM lst)(length lst)))

(define ex_list (list 4 23 13 4))
(SUM ex_list)
_________________________________
Output: 11
```
* We can also observe that instead of typical programming languages, mathematical operators in racket are quite different. Where most modern languages would have the user input something like `x = 4 / 3` to denote `x equals 4 divided by three`, in Racket it looks like this: 

```
(set! x (/ 4 3))
```

* It addresses logical operators the same way, where it uses `(> x 5)` to state: `if x is greater than 5`. Another observation we can make about the above code is that there is no 'main' body in Racket, instead, we can issue statements wherever we want to. 


## Data Structures and Libraries :sob:
* For it's data structures, racket does not support many common structures such as linked lists, arrays or array-lists by default, though it can support arrays with `math/arrays` library. In our assignment, we primarily made use of lists in Racket, although even those are somewhat different than what one might expect. Here is a sample bit of code utilizing a list in Racket:
```
(define (reverse_list lst)
  [if (null? lst) null
      [append (reverse_list (rest lst))(list [first lst])]])

(reverse_list '(1 2 3 4 5))

(define (append_value_to_list lst val)
  (append lst val)
  )

(define lst (list 1 2 3))
(append_value_to_list lst 4)


(define lst2 (list 4 5 6))
(append_value_to_list lst lst2)


(define (append_no_arg)
  (append lst 99))

(append_no_arg)
____________________________
Output: 
'(5 4 3 2 1)
'(1 2 3 . 4)
'(1 2 3 4 5 6)
'(1 2 3 . 99)
```

* For the first function in the above code, we see that a function called `reverse_list` that takes in a list and reverses it. To accomplish this, checks if the list is null, and if it is not it appends the first value in the list to the tail end of the rest of the list (not including the first value). In order to instantiate the list we can call the function with `'(some numbers)` in order to pass in a list. For the second function, we append a value to the end of a list by defining a list variable and calling the `append` function. The output here probably isn't what we might expect since it appends a `.` as well as the value that we pass into the function. This is what happens when you try to append something that is not a list to a list in Racket, and as we can see in the third function call, when we append two lists together it doesn't contain the `.`. For the fourth function call we see it call `append_no_arg` where the function doesn't take in an argument at all. Here, it uses the same `lst` that we used earlier even though we didn't pass it into the function. However, it still appends the value `99` to `lst` regardless. From this we can tell that Racket doesn't really use scope in the same way that normal programming languages do. 

## Supported Paradigms :sob:
* While Racket does support procedural, functional and logical programming, that is in fact the only thing that it truly supports. It cannot be used for object oriented programming, and attempting to push the limits of what Racket can do for modern programming is a monumental task. Instead, Racket is primarily used for its fantastic macro support, and the fact that Racket is a language made for creating programming languages. To answer the question of "Is Racket pass by value or reference?" let's look at some code again:

```
(define (setList)
  (set! lst3(append lst3( list 98))))

(define (append_no_arg)
  (append lst 99))

(define lst3 (list 7 8 9))
(define lst (list 1 2 3))

(append_no_arg)
(println lst)

(setList)
(println lst3)
______________
Output:
'(1 2 3 . 99)
'(1 2 3)
'(7 8 9 98)
```

* Here, we reuse some of the previous functions. We can observe that the `append_no_arg` function uses `append` on the list called `lst` and adds 99 to it. When we print it however we see that it's missing the `. 99`, so what happened? Racket functions appear to be pass by value then given our observation that the `lst` variable doesn't get changed outside of the `append_no_arg` function. However, in the `setList` function we see the use of the `set!` function which actually does alter `lst3`. 

## Under the Hood :sob:
* Racket supports both scripting and memory access, which helps to make it a very versatile language. For memory access it supports the use of the `malloc` function as well as allocation functions provided by the garbage collector. Racket files can be turned into executable scripts on Unix and Mac OS, however for Windows a compatibility layer such as Cygwin supports the same kind of scripts, or scripts can be implemented as batch files. In a Unix environment a Racket file can be turned into an executable script using the shell’s #! convention. Being that Racket was intended to be used for the creation of programming languages, it supports a wide range of integration options as well. 

## Pros v.s Cons :thumbsup: :thumbsdown:
| Pros | Cons |
| ---- | ---- |
| You can write working code in very few lines | Its own documentation is hard to read and lacks good examples |
| Dynamic typing allows for faster and easier programming | It's method signatures are very odd  |
| Is very spatially efficient for running algorithms | Is very slow for algorithms compared to other languages |
| Can be used for functional and logical programming | Has no object oriented use cases |