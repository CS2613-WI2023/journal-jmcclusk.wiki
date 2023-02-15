## Data Structures and Libraries  :blue_book:
* JavaScript (JS) is a tool that is used for a wide variety of applications, and as such it had a great deal of available data structures and libraries. As for libraries, JS is a tool commonly used for web/front end development and therefore has many libraries that aid in the creation of such tools. For our assignment we used NodeJS which is used as an open-source, cross platform JavaScript run time environment that allows us to run applications outside of a browser environment. In order to use this tool, we run our programs from the terminal using the following syntax:

    `$ node Program.js`

* The data structures within JavaScript mirror those available in Java itself, so the user has access to Stacks, Linked Lists, Arrays, Trees, etc. Let's look at a traditional array:

    In Java an array of names might be declared like so:

    `String[] names = {"Quincey", "Pat", "Etienne", "Psi", "Gwendolyn"}`

    In JS however, it would look like:

    `var names = ["Quincey", "Pat", "Etienne", "Psi", "Gwendolyn"]`

  Clearly there are a few differences, firstly you might notice that we don't declare "String" in front of our variable. JavaScript is a dynamically typed language so we don't need to specify "String" before our variable. Speaking of variables, in JS there are three different kinds of variables, one of which is being used above. We can instantiate a variable using the "var", "const" and "let" keywords, and while these all allow us to create a variable, they do differ from each other in a few key ways. 

| var | const | let |
| ---- | ---- | ---- |
| Variable scope is limited to the function the variable is declared in | Scope is limited to the block the variable is declared in | Scope is limited to the block the variable is declared in |
| Can be reassigned | Can be reassigned | Cannot be reassigned |
| Can be redeclared | Cannot be redeclared | Cannot be redeclared | 


## Syntax and Semantics  :pencil2:
The syntax of JS somewhat resembles a mix of Python and Java, where most variables don't need to be explicitly declared, but in some cases need to be. Here is a quick example of an object class, and it being used in a short driver.

```
class Saddle{
    constructor(material,width,costToRent){
        this.material = material;
        this.width = width;
        this.costToRent = costToRent;
    }
    getMaterial(){
        return this.material;
    }
    getWidth(){
        return this.width;
    }
    getCost(){
        return this.costToRent;
    }
}

let saddle = new Saddle("Leather", 50, 25);
console.log("Saddle material: " + saddle.getMaterial());
console.log("Saddle width: " + saddle.getWidth())
console.log("Saddle cost: $" + saddle.getCost());
________________________________________________________
Leather
50
$25
```
There are quite a few things that we can observe from this short piece of code. Firstly, we can see that in the constructor the instance variables don't need to be typed, and will take on the type of its input. Second, we may observe that unlike in Java, we need not but a semi-colon at the end of our lines, and that it is instead indent oriented. If it makes it more readable for you, then you can use semi-colons with no issues. We can also see that how we print to the console is done using ``` console.log("String to print") ```, instead of ```System.out.println("Something to print")``` like Java uses. Concatenation of outputs is done using the ```+``` operator, and JS also supports use of logical operations such as ```&, ||, !=```. Within our functions for the Saddle class, another observation we can make is that we do not have to specify what the function is returning, whereas in Java this would be necessary. This looseness with requirements in JS allows the programmer to be faster and more flexible with their programming, but does allow for the possibility of errors that might otherwise be avoided in a stricter environment, as well it can be harder to debug.


## Supported Paradigms  :computer:

In its current iteration, JS supports object-oriented, functional and procedural programming by default. With the inclusion of the LogicJS library, it can also be used to support logical programming as well. JS can also be used for both declarative and imperative programming, since you can be explicit as to the requirements for a function, or abstract them away and focus on the result. Here's an example showing the difference between the two, cited from [[https://www.linkedin.com/pulse/imperative-vs-declarative-programming-javascript-yehuda-margolis]].

```
//Imperative
const doubleMapImperative = numbers =:> {
    const doubled = [];
    for (let i = 0; i < numbers.length; i++){
        doubled.push(numbers[i] * 2);
    }
    return doubled;
};

//Declarative
const doubleMapDeclarative = numbers => numbers.map(n => n * 2);

```

JS as a programming language is pass by value for variables and pass by reference for objects, and it uses both dynamic and static typing, should the programmer wish to specify. It also support inheritance, but not multiple inheritance. In the following example, some of these paradigms are demonstrated.
```
function mult(x,y){
    return x*y;
}

let x = 2;
let y = 5;
console.log(mult(x,y))
______________________
Outputs:
10
```
```
function modify(x){
    x += 10
    console.log("Inside function x = " + x)
}

x = 5
console.log(x)
modify(x)
console.log(x)
______________
Outputs:
5
Inside function x = 15
5
```

- Does the language support polymorphism or inheritance or some similar concepts, what about multiple inheritance?



## Under the hood  :car:
Given the name it is probably fairly obvious that JS is indeed a scripting language built off of the back of Java. Given this, it is also capable of programming though in my experience with it, if all you wanted to do was program I would pick a different language. Given it's built off of Java, it also treats memory the same way. JS automatically allocates memory that is needed, uses it during the execution, and then releases it when it is no longer required. 

As for its possibility of integration with other programs and languages, JS is widely used in programming application where multiple different environments and languages work together to blend front end and back end together. Part of the reason for this is Java's long history of integration among other applications and languages, and another part of it is it's large catalogue of APIs and libraries.

## Pros v.s Cons :thumbsup: :thumbsdown:
| Pros | Cons |
| ---- | ---- |
| Very easy to learn for both beginners and experienced programmers | Its own documentation is much harder to read than other languages |
| Dynamic typing allows for faster and easier programming | Using indentation to indicate blocks of code can become confusing when working with large programs |
| Can be used for programming and scripting | Can have a very slow run time for certain processes and algorithms |
| Can be used for functional and object oriented programming | Not very memory efficient |