# Literature Review
* [Microsoft F# styleguide](https://docs.microsoft.com/en-us/dotnet/fsharp/style-guide/conventions)
* [FSharpLint](https://github.com/jovanhan2/F-Sharp-Analyser/wiki/FSharpLint)
* [Hints](https://github.com/jovanhan2/F-Sharp-Analyser/wiki/Hints)
* [HLint](https://github.com/jovanhan2/F-Sharp-Analyser/wiki/HLint)
* [Elixir - Credo](https://github.com/rrrene/credo)
* [Scala - Scala Style](http://www.scalastyle.org/)
* [Scala - Scapegoat](https://github.com/sksamuel/scapegoat)
* [Scala - wartRemover](https://github.com/wartremover/wartremover)
* [Scala - Linter](https://github.com/HairyFotr/linter)
* [Scala - Abide](https://github.com/scala/scala-abide)
* [Scala - clippy](https://github.com/softwaremill/scala-clippy)
  
# Features of desired analyzer
* Learning guidelines
    * feature to warn user when using immutable code
* Finding probable bugs
    * error after function ends (e.g.  missing bracket)
    * names of variable indicate what program is doing 
        * NLP,ML,AI
    * 
* Locating dead code
* Detecting performance issues 
    * might be better way of doing certain things?
    * turn on performance optimisation -> use mutable in certain cases [resource](https://docs.microsoft.com/en-us/dotnet/fsharp/style-guide/conventions)
        * however wrap them in immutable interfaces
* Improving code structure and maintainability
    * Refactor complex expressioons
    * Replace anon functions with subfunctions
    * Unifcation, is there any other alternative that would be better e.g. ```concat (map f x) ==> concatMap f x``` 
* Conforming to coding guidelines and standards (styling)
* Conforming to specifications
* 
# Useful guidelines
* Improve code and teach author **better** style. Doing modifications one by one individually improves style (Hlint)
* Ignore/suppress hints based on user input, as hints do not always make sense
* exit status for users to immediately know what error has occured
```
consistency:  1
design:       2
readability:  4
refactor:     8
warning:     16
```
So 12 means readability + reafactoring
* 