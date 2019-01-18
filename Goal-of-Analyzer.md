# What does the analyzer do?
Tackles heuristics that are hard to track down, targeted especially at beginners.

Each will be labelled
* easy 
* medium
* hard

Depending on the expected difficulty of implementation. Each seperate analyzer will target areas to help the programmer write better code and understand what they are writing. The idea is that the programmer can choose the different analyzers they wish to run. For example, a seasoned functional programmer would not appreciate a Learning analyzer, but could find the Smart Sensing analyzer useful.



* Background
* F# Analyzer
  * Features (Group them by categories)
    * Errors made


## Readability, Typography (easy)

This analyzer deals with how the code is written with emphasis on readability.

* linelegth
* max chars
* nesting of statements
* number of parameters to a function
* lambda function to be removed


## Learning, tutorial hints (medium)

### Why? 
Functional programming exists within several procedural languages such as Javascript and Lambdas in modern C++ and therefore would be incredibly useful.

These give the user insight into why something might be better written a certain way with equal semantic meaning. These hints will assume the user is unfamiliar with functional langauges.

Alongside explanations, a graphical animation for main functions of F# (fold, reduce, etc) can be displayed to the user.
In many cases, learning via a animated images instead of text can boost [understanding](https://www.motocms.com/blog/en/visual-content-vs-text-content/)

Often compiler hints are obscure and the solution is quite hard to find, especially for programmers new to the language. Upon compiler errors, the analyzer will determine (if any) of these errors occur, and highlight to the user the possible correct solution. E.g. perhaps you meant *this*?

### What exists already, and how is this different?

***NEED TO RESEARCH***

### Examples 

Some of these are from FSharp fun and profit, my own experience, as well as common errors on the web. These are all referenced.

* [FSharpFunProfit](https://fsharpforfunandprofit.com/troubleshooting-fsharp/)
#### Using paranthesis when calling functions

No paranthesis when calling functions. This is because white space is the standard separator for function parameters.

```fsharp
let result = add (1 2)  //wrong
// error FS0003: This value is not a function and cannot be applied
let result = add 1 2    //correct
```

#### Tuples are not multiple parameters

Anything with a comma is a tuple. A tuple is considered one object. 
```fsharp
addTwoParams (1,2)  // trying to pass a single tuple rather than two args
   // error FS0001: This expression was expected to have type
   // int but here has type 'a * 'b 
```
### Too few/Too many arguments

Given a function that takes one tuple,

```fsharp
functionWithTuples (x,y)

``` 
Calling it with two arguments produces an obscure error

```fsharp
functionWithTuples 1 2   // trying to pass two args rather than one tuple
  // error FS0003: This value is not a function and cannot be applied
  
```
While passing too few arguments is fine(partial application), passing too many arguments produces this rather strange error. In other languages a simpler error might be "there are too many arguments to functionWithTuples, which expected 1 but got 2".

### Lists and tuples

Lists uses `;` to seperate items, where as tuples use `,` to seperate elements. 

If the user calls a list function (e.g. map) on a tuple then it is likely the the programmer meant it to be a list.
```fsharp
let list1 = [1,2,3]    // wrong! This is a ONE-element list containing 
                       // a three-element tuple
let list1 = [1;2;3]    // correct

type Customer = {Name:string, Address: string}  // wrong
type Customer = {Name:string; Address: string}  // correct

```

### Not and !=
The exclamation point `!` is not the `NOT` operator in F#. 
```Fsharp
let y = true
let z = !y
// => error FS0001: This expression was expected to have 
// type 'a ref but here has type bool 
```

A suggestion might be 
* `let z = not y` for the boolean `NOT` operator
* `let z = 1 <> 2` for the not equal operator (`!=`) in most languages


### Dont use mutable/loops!
As a beginner a common mistake when starting out is using mutable/loops in order to follow more procedural approaches.

### Function signatures
This section will explain to the user why function signatures are as they are e.g. why arguments passed into a function really only have one argument,  [currying](https://fsharpforfunandprofit.com/posts/currying/) `int -> int -> int`


### [Don’t mistake simple values for function values](https://fsharpforfunandprofit.com/troubleshooting-fsharp/#dont-mistake-simple-values-for-function-values)

If you are trying to create a function pointer or delegate, watch out that you don’t accidentally create a simple value that has already been evaluated.

If you want a parameterless function that you can reuse, you will need to explicitly pass a unit parameter, or define it as a lambda.

```fsharp
let reader = new System.IO.StringReader("hello")
let nextLineFn   =  reader.ReadLine()  //wrong
let nextLineFn() =  reader.ReadLine()  //correct
let nextLineFn   =  fun() -> reader.ReadLine()  //correct

let r = new System.Random()
let randomFn   =  r.Next()  //wrong
let randomFn() =  r.Next()  //correct
let randomFn   =  fun () -> r.Next()  //correct

```
 
## Obscure compiler/parsing errors, heuristics


## Smart sensing, context
* White space
* Naming of varaiables


# Why are you doing it?
* Rosyln analyzers
* Context
* Others
* [Roslyn vs Static code](https://docs.microsoft.com/en-us/visualstudio/code-quality/roslyn-analyzers-overview?view=vs-2017)