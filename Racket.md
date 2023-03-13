## Racket Syntax and Semantics :sob:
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