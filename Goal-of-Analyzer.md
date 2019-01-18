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
### What exists already, and how is this different?

***NEED TO RESEARCH***

### Examples 

#### Using paranthesis when calling functions

```fsharp

```

### Function signatures
This section will explain to the user why function signatures are as they are e.g. why arguments passed into a function really only have one argument,  [currying](https://fsharpforfunandprofit.com/posts/currying/) `int -> int -> int`

## Obscure compiler/parsing errors, heuristics


## Smart sensing, context
* White space
* Naming of varaiables


# Why are you doing it?
* Rosyln analyzers
* Context
* Others
* [Roslyn vs Static code](https://docs.microsoft.com/en-us/visualstudio/code-quality/roslyn-analyzers-overview?view=vs-2017)