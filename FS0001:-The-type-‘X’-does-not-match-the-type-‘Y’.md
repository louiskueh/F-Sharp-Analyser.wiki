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

The analyzer will provide the feature of the more complicated case as it is 
* not supported in Ionide 
* produces an obscure message for novice programmers

This will be  the case for the following errors below as well.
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
This error seems to be relatively straightforward especially if you are coming from a standard procedural programming background. It will not be included in the Analyzer.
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
let reader = new System.IO.StringReader("hello");
let line = reader.ReadLine     // no compiler error even though it is wrong!
printfn "The line is %s" line    // compiler error here

```
This is one that is hard to catch, as the error message is rather obscure. Many .NET library functions require the unit parameter `let line = reader.ReadLine()` and so this will be included in the Analyzer

```fsharp
// ==> error FS0001: This expression was expected to have type string  
// but here has type unit -> string 
```

### E. Straightforward type mismatch
This error message is straightforward, and novice programmers can see that a type is wrong. As such this will not be included in the analyzer.

```fsharp
printfn "hello %s" 2
// => error FS0001: This expression was expected to have type string  
// but here has type int
```

### F. Inconsistent return types in branches or matches
Every branch/match must return the same type. This can be particularly obscure. In this case the Ionide extension for VS Code already does this well, so no need to include it.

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

Additionally writing lambda functions without paranthesis can lead to obscure errors

```fsharp
let mappedList = List.map fun x -> x + 1 list1
//error FS0010: Unexpected keyword 'fun' in binding. Expected incomplete structured construct at or before this point or other token.
```

## FS0003: This value is not a function and cannot be applied
### Using paranthesis when calling functions

No paranthesis when calling functions. This is because white space is the standard separator for function parameters.

```fsharp
let result = add (1 2)  //wrong
// error FS0003: This value is not a function and cannot be applied
let result = add 1 2    //correct
```