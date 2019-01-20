- [What does the analyzer do?](#what-does-the-analyzer-do)
- [Readability, Typography (easy)](#readability-typography-easy)
- [Learning, tutorial hints (medium)](#learning-tutorial-hints-medium)
  - [Why?](#why)
    - [What is meant by obscurity](#what-is-meant-by-obscurity)
  - [What exists already, and how is this different?](#what-exists-already-and-how-is-this-different)
  - [Example of specific problems](#example-of-specific-problems)
    - [Using paranthesis when calling functions](#using-paranthesis-when-calling-functions)
    - [Tuples are not multiple parameters](#tuples-are-not-multiple-parameters)
    - [Too few/Too many arguments](#too-fewtoo-many-arguments)
    - [Lists and tuples](#lists-and-tuples)
    - [Not and !=](#not-and)
    - [Dont use mutable/loops!](#dont-use-mutableloops)
    - [Function signatures](#function-signatures)
    - [Don’t mistake simple values for function values](#dont-mistake-simple-values-for-function-values)
  - [Examples of F# Compiler Errors](#examples-of-f-compiler-errors)
  - [FS0001: The type ‘X’ does not match the type ‘Y’](#fs0001-the-type-x-does-not-match-the-type-y)
    - [A. Can't mix floats and ints](#a-cant-mix-floats-and-ints)
    - [B. Using the wrong numeric type](#b-using-the-wrong-numeric-type)
    - [C. Passing too many arguments to a function](#c-passing-too-many-arguments-to-a-function)
    - [D.Passing too few arguments to a function](#dpassing-too-few-arguments-to-a-function)
    - [E. Straightforward type mismatch](#e-straightforward-type-mismatch)
    - [F. Inconsistent return types in branches or matches](#f-inconsistent-return-types-in-branches-or-matches)
    - [G. Watch out for type inference effects buried in a function](#g-watch-out-for-type-inference-effects-buried-in-a-function)
    - [H. Comma instead of space/semicolon](#h-comma-instead-of-spacesemicolon)
    - [I. Tuples must be the same type to be compared or pattern matched](#i-tuples-must-be-the-same-type-to-be-compared-or-pattern-matched)
    - [J. ! is not the `NOT` operator](#j--is-not-the-not-operator)
    - [K. Operator precedence](#k-operator-precedence)
- [Smart sensing, context, Analyzer](#smart-sensing-context-analyzer)
- [Why are you doing it?](#why-are-you-doing-it)

# What does the analyzer do?
Tackles heuristics that are hard to track down, targeted especially at beginners.

Each will be labelled
* easy 
* medium
* hard

Depending on the expected difficulty of implementation. Each seperate analyzer will target areas to help the programmer write better code and understand what they are writing. The idea is that the programmer can choose the different analyzers they wish to run. For example, a seasoned functional programmer would not appreciate a Learning analyzer, but could find the Smart Sensing analyzer useful.

* Readability, Typography Analyzer
* Learning Analyzer
    * Example of problems
    * Obscure compiler/parsing errors

* Smart sensing, context

* Background
* F# Analyzer
  * Features (Group them by categories)
    * Errors made


# Readability, Typography (easy)

This analyzer deals with how the code is written with emphasis on readability.

* linelegth
* max chars
* nesting of statements
* number of parameters to a function
* lambda function to be removed


# Learning, tutorial hints (medium)

## Why? 
Functional programming exists within several procedural languages such as Javascript and Lambdas in modern C++ and therefore would be incredibly useful.

These give the user insight into why something might be better written a certain way with equal semantic meaning. These hints will assume the user is unfamiliar with functional langauges.

Alongside explanations, a graphical animation for main functions of F# (fold, reduce, etc) can be displayed to the user.
In many cases, learning via a animated images instead of text can boost [understanding](https://www.motocms.com/blog/en/visual-content-vs-text-content/)

Often compiler hints are obscure and the solution is quite hard to find, especially for programmers new to the language. Upon compiler errors, the analyzer will determine (if any) of these errors occur, and highlight to the user the possible correct solution. E.g. perhaps you meant *this*?
### What is meant by obscurity

## What exists already, and how is this different?

The learning Analyzer differs from other analyzers out there in the sense that .. ***NEED TO RESEARCH***
below in that most of the things listed would be clear to any intermediate F# Programmer from their knowledge of F# or experience when writing code. 

***NEED TO RESEARCH***

## Example of specific problems

Some of these are from FSharp fun and profit, my own experience, as well as common errors on the web. These are all referenced.

* [FSharpFunProfit](https://fsharpforfunandprofit.com/troubleshooting-fsharp/)

### Using paranthesis when calling functions

No paranthesis when calling functions. This is because white space is the standard separator for function parameters.

```fsharp
let result = add (1 2)  //wrong
// error FS0003: This value is not a function and cannot be applied
let result = add 1 2    //correct
```

### Tuples are not multiple parameters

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
 
## Examples of F# Compiler Errors
These examples are identical to `Example of specific problems`. In this section common compiler errors  that are obscure (for beginners) are targeted. Instead of targeting common problems, here the error messages of each `FS00X` compiler errors are broken down into the possible causes and solution.

## FS0001: The type ‘X’ does not match the type ‘Y’
This is the [most common error](https://fsharpforfunandprofit.com/troubleshooting-fsharp/#FS0001A) which is the consensus (***ADD REF HERE***) from internet research. For my own experience I have encountered this message more frequently than other messages. This could be due to the lack of understanding about types in F#.


| The type 'float' does not match the type 'int'                                                                              | A. Can't mix floats and ints                                                                                                                    |
|-----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| The type 'int' does not support any operators named 'DivideByInt'                                                           | A. Can't mix floats and ints                                                                                                                    |
| The type 'X' is not compatible with any of the types                                                                        | B. Using the wrong numeric type.                                                                                                                |
| This type (function type) does not match the type (simple type). Note: function types have a arrow in them, like  'a -> 'b. | C. Passing too many arguments to a function.                                                                                                    |
| This expression was expected to have (function type) but here has (simple type)                                             | C. Passing too many arguments to a function.                                                                                                    |
| This expression was expected to have (N part function) but here has (N-1 part function)                                     | C. Passing too many arguments to a function.                                                                                                    |
| This expression was expected to have (simple type) but here has (function type)                                             | D. Passing too few arguments to a function.                                                                                                     |
| This expression was expected to have (type) but here has (other type)                                                       | E. Straightforward type mismatch. F. Inconsistent returns in branches or matches. G. Watch out for type inference effects buried in a function. |
| Type mismatch. Expecting a (simple type) but given a (tuple type). Note: tuple types have a star in them, like  'a * 'b.    | H. Have you used a comma instead of space or semicolon?                                                                                         |
| Type mismatch. Expecting a (tuple type) but given a (different tuple type).                                                 | I. Tuples must be the same type to be compared.                                                                                                 |
| This expression was expected to have type 'a ref but here has type X                                                        | J. Don't use ! as the "not" operator.                                                                                                           |
| The type (type) does not match the type (other type)                                                                        | K. Operator precedence (especially functions and pipes).                                                                                        |


### A. Can't mix floats and ints
While the error message 

```fsharp
3 + 2.0 // wrong
// => error FS0001: The type 'float' does not match the type 
float 3 + 2.0 // corrrect
```
seems to be quite clear, the issue can occur in more complicated cases (particularly library functions) where it is not clear why that is the case.

```fsharp
[1..10] |> List.average   // wrong
   // => error FS0001: The type 'int' does not support any 
   // operators named 'DivideByInt'
```

The solution is to cast to a float first.

```fsharp
[1..10] |> List.map float |> List.average  //correct 
[1..10] |> List.averageBy float  //correct (uses averageBy)

```
### B. Using the wrong numeric type

When using wrong types the error message seems like it does not relate to the given code:

```fsharp
printfn "hello %i" 1.0  // should be a int not a float
  // error FS0001: The type 'float' is not compatible 
  // with any of the types byte,int16,int32.
```

A possible suggestion is to cast it first 
```fsharp
printfn "hello %i" (int 1.0)
```

### C. Passing too many arguments to a function
This error was one that I personally often encountered when I started learning F, 

Running FSharp with Ionide: 

![1 c](https://user-images.githubusercontent.com/2521843/51426916-f51a1280-1be8-11e9-86f8-14fee47201ee.PNG)

Notably the first function is being read as `int -> int -> (int -> obj)` due to the incorrect result line below. Removing the line gives

![1c2](https://user-images.githubusercontent.com/2521843/51426946-49bd8d80-1be9-11e9-98b3-58cb3091aad8.PNG)

which is the correct expression. Running the code gives

```fsharp
// ==> error FS0001: The type ''a -> 'b' does not match the type 'int'
```

For beginner programmers this is a particular error that does not seem to make much sense. From reading the error message, it seems as though one of the types of the argument is incorrrect when in reality there are too many arguments.

In reality this is due to [currying](https://fsharpforfunandprofit.com/posts/currying/) 

```fsharp
let add x y = x + y
let result = add 1 2 3
// ==> error FS0001: The type ''a -> 'b' does not match the type 'int'
```
Essentially the compiler is expecting another function but only gets a int in the function definition.

```fsharp

let add x = // 3 parameter version
    let subFunction y =
        let subFunction2 z =
            x + y + z
        subFunction2 // return the subfunction
    subFunction
let result = add 1 2 3
```

Breaking it down, the curried version

```fsharp
let add x = // only 1 parameter
    let subFunction y =
        x + y // x is in scope, no need to pass
    subFunction // return the subfunction
// the `x` parameter is baked in
```

Passing in one argument to the function the `subFunction y` is returned (with x baked in).


Another example would be: 

```fsharp
let add1 x = x + 1
let x = add1 2 3
// ==> error FS0003: This value is not a function 
// and cannot be applied
```

And breaking down the call:

```fsharp
let add1 x = x + 1
let intermediateFn = add1 2   //returns a simple value
let x = intermediateFn 3      //intermediateFn is not a function!
// ==> error FS0003: This value is not a function 
// and cannot be applied
```



###  D.Passing too few arguments to a function
Because of partial application in F#, functions with too few arguments will return a parameter baked in.

```fsharp
let line = reader.ReadLine()      //correct
printfn "The line is %s" line     //no compiler error
```
### E. Straightforward type mismatch
This error message is straightforward, and novice programmers can see that a type is wrong. As such this will not be included in the analyzer.

```fsharp
printfn "hello %s" 2
// => error FS0001: This expression was expected to have type string  
// but here has type int
```

### F. Inconsistent return types in branches or matches
Every branch/match must return the same type. This can be particularly obscure. In this case the Ionide extension for VS Code already does this well.

![image](https://user-images.githubusercontent.com/2521843/51438201-daa37000-1ca0-11e9-897c-c5b667836a31.png)


### G. Watch out for type inference effects buried in a function
Similar to `E`, a function may have a baked in type defined, 

```fsharp
let do y = 
   // do something
   printfn "y is %s" y

do 1
// => error FS0001: This expression was expected to have type string  
// but here has type int 
```
This error is quite clear. The programmer will look for something expecting a string and should find the `%s` relatively easily. As such this will not be included in the analyzer.

### H. Comma instead of space/semicolon
As mentioned earlier commas exists only in tuples, while in many other languages it is used to define multiple arguments to a functions.

```fsharp
// define a two parameter function
let add x y = x + 1

add(x,y)   // FS0001: This expression was expected to have 
           // type int but here has type 'a * 'b 
```
The error message can be obscure to novice programmers who have not encountered a tuple before.
### I. Tuples must be the same type to be compared or pattern matched
![image](https://user-images.githubusercontent.com/2521843/51438267-0d9a3380-1ca2-11e9-9f01-e4dd116c3e2e.png)

Comparing tuples of the same type can lead to a rather obscure message as shown above. This comparison also includes calling a function argument with different lengths of tuple

```fsharp
let f(x,y) = x - y
let temp = (1,2,3)
f temp
// Tuples have differing lengths 2 and 3
```
In this case Ionide already highlights to the user that the tuples have differing lengths, so this particular feature will not be included.

### J. ! is not the `NOT` operator
```fsharp
let y = true
let z = !y     //wrong
// => error FS0001: This expression was expected to have 
// type 'a ref but here has type bool 
```
This is a obscure error. However Ionide currently displays a clear error as shown below 
![image](https://user-images.githubusercontent.com/2521843/51438378-556d8a80-1ca3-11e9-947a-f2b86e38f8d3.png)

To fix simply use the not keyword : ``` let z = not y```
This feature will not be included.

### K. Operator precedence 
In F# operator precedence can cause obscure errors as there is no clear message why the error has occured.
```fsharp
String.length "hello" + "world"
   // => error FS0001: The type 'string' does not match the type 'int'\

// what is really happening
(String.length "hello") + "world" 
```
A simple fix is to use parantheses 
```fsharp
String.length ("hello" + "world")  // corrected
```

In contrast the pipe operator has low precedence compared to other operators. In the below example the pipe takes the whole expression to its left, leading to an error.
```fsharp
let result = 42 + [1..10] |> List.sum
 // => => error FS0001: The type ''a list' does not match the type 'int'

// what is really happening
let result = (42 + [1..10]) |> List.sum 

// fix with paranthesis
let result = 42 + ([1..10] |> List.sum)
```
# Smart sensing, context, Analyzer
* White space
* Naming of varaiables


# Why are you doing it?
* Rosyln analyzers
* Context
* Others
* [Roslyn vs Static code](https://docs.microsoft.com/en-us/visualstudio/code-quality/roslyn-analyzers-overview?view=vs-2017)