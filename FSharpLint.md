# [F-sharp Lint](http://fsprojects.github.io/FSharpLint/)
access list here [stackoverflow](https://stackoverflow.com/questions/37797304/code-analysis-in-f)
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


