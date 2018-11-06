# [F-sharp Lint](http://fsprojects.github.io/FSharpLint/)
 
* [Hints](https://github.com/jovanhan2/F-Sharp-Analyser/wiki/Hints) - write own rules and suggestions
* [NameConventions]() - rules that define stylistic naming conventions
* [SourceLength]() - rules that analyse sections of code, e.g. complexity, max lines in a function
* [Typography]()  - analyse text in a file, e.g. max chars on line, trailing white space
* [NestedStatements]() - check depth of nested elements
* [Number of Items]() - check number of parameters to a function
* [Function Reimplementation]() - highlight lamda function to be removed 
```fsharp 
fun x y -> x + y fun x y -> foo x y 
```

Chaining functions

```fsharp
fun x -> not(isValid(x)) fun x -> x |> isValid |> not
```

* [XmlDocumentation]() - check if xml
* [Binding]() - binding errors
* [RaiseWithTooManyARguments]() - raise? - passed with too many arguments

# [Haskel - HLint](https://github.com/ndmitchell/hlint)
* bracket reduction only (e.g. ```(foo) => foo```)
* imports => ```import A(B); import A(C) = import A(B,C)```
## lambda
```

 Concept:
    Remove all the lambdas you can be inserting only sections
    Never create a right section with +-# as the operator (they are misparsed)
    Rules:
    fun a = \x -> y  -- promote lambdas, provided no where's outside the lambda
    fun x = y x  -- eta reduce, x /= mr and foo /= symbol
    \x -> y x  -- eta reduce
    ((#) x) ==> (x #)  -- rotate operators
    (flip op x) ==> (`op` x)  -- rotate operators
    \x y -> x + y ==> (+)  -- insert operator
    \x y -> op y x ==> flip op
    \x -> x + y ==> (+ y)  -- insert section,
    \x -> op x y ==> (`op` y)  -- insert section
    \x -> y + x ==> (y +)  -- insert section
    \x -> \y -> ... ==> \x y -- lambda compression
    \x -> (x +) ==> (+) -- operator reduction

```
```haskell
foo xs = concat (map op xs) => concat . map op = > concatMap
```
* Improve code and teach author **better** style. Doing modifications one by one individually improves style.

* Display semantically changing hints
* Severity
  * Error - parse error
  * warning - ```concat (map f x ) => concatMap f x```
  * suggestion - worthwhile but not to be applied blindly
* Ignore/suppress hints based on user input, as hints do not always make sense
# [Elixir - Credo](https://github.com/rrrene/credo)
