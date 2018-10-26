# List of similar projects
* [F-sharp Lint](http://fsprojects.github.io/FSharpLint/)
  * Only checks style
  * Uses **MS Build Task** / console
  * Within [*ionide*](https://github.com/ionide/ionide-vscode-fsharp) 
  * Utilizes [**hints**](http://fsprojects.github.io/FSharpLint/Hints.html) analyzer to parse ast and enables users to write their own rules

```The Hints analyser is inspired by HLint. The hints let users easily write their own rules which are matched against linted code and when matched produce a suggestion that the user provides as part of the hint.```



let the user know of problems through [matching user defined hints](http://fsprojects.github.io/FSharpLint/Hints.html) a la [HLint](http://community.haskell.org/~ndm/hlint/), and also by using custom rules written in F# similar to the rules in [Mascot](http://mascot.x9c.fr/manual.html) and [StyleCop](http://stylecop.codeplex.com/).

E.g. 
```fsharp
Consider changing `ExampleInterface` to be prefixed with `I`.
Error in file Program.fs on line 1 starting at column 5
type ExampleInterface =
     ^

Consider changing `print` to PascalCase.
Error in file Program.fs on line 2 starting at column 19
   abstract member print : unit -> unit
                   ^

If `(+)` has no mutable arguments partially applied the lambda can be removed.
Error in file Program.fs on line 6 starting at column 23
    let x = List.fold (fun x y -> x + y) 0 [1;2;3]
```


* [Haskel - HLint](https://github.com/ndmitchell/hlint)
* [Elixir - Credo](https://github.com/rrrene/credo)
  * Static analysis with focus on **teaching** and **consistency**
* [Rosyln C# - However it's Procedural programming](https://docs.microsoft.com/en-us/visualstudio/extensibility/getting-started-with-roslyn-analyzers?view=vs-2017)