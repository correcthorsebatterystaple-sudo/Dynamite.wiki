In DeviousYarn, everything is a function; strings are functions, numbers are functions, functions are functions, everything. Functions can be called in a multitude of ways. Lets make like Lindsay Lohan and run over them real quick.

### By Themselves
A function without argument is both the most common and the loneliest type of function. The syntax is simple and useful, but it breaks the poor little function's heart.
To call a function without an argument, simply type: 
* `functionName`

### With a Single Argument
For the more conservative among us, functions can be called monogamously using the ':' keyword.
To call a monogamous function, simply type: 
* `functionName:argument`

You can't immediately nest two monogamous functions in the current implementation of DeviousYarn, such as `functionName:funcTwo:argument`, but you can nest a polygamous function within a monogamous function.

### With Multiple Arguments
Functions can be called polygamously in a multitude of ways. 
Here are a few examples:
* `functionName{statements}`
* `functionName(statements)`
* `functionName[statements]`
* `functionName f statements j`

### Setting Variables
Setting variables is one of the few things done in DeviousYarn through syntax and not via another function, but it can be if you prefer. 

To set a variable, you have two main ways:

`pirateSpeak = o:'ahoy!'`

```set { pirateSpeak
    o:'ahoy!'
}```