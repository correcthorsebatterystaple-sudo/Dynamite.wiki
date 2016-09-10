# Functions
In DeviousYarn, everything is a function; strings are functions, numbers are functions, functions are functions, everything. This isn't because I have some desire to make a functional programming language, but just because it's the most minimal way to implement an Abstract Syntax Tree. Functions can be called in a multitude of ways. Lets make like Lindsay Lohan and run over them real quick.

### By Themselves
A function without an argument is both the most common and the loneliest type of function. The syntax is simple and useful, but it breaks the poor little function's heart.
To call a function without an argument, simply type: 
* `functionName`

### With a Single Argument
For the more conservative among us, functions can be called monogamously using the ':' keyword.
To call a monogamous function, simply type: 
* `functionName:argument`

### With Multiple Arguments
Functions can be called polygamously in a multitude of ways. 
Here are a few examples:
* `functionName{argument argument}`
* `functionName(argument argument)`
* `functionName[argument argument]`

### With Infix Fang Notation
Through the magic of DeviousYarn, any function has the potential to be an infix function. You don't need to modify the function, simply call it using a pair of tokens. If you ever think to yourself "Man, infix fangs are lame", remember that infix fangs are the reason you never have to use commas after arguments or semicolons at the end of statements.

To call a function as infix, simply enclose the call inside of two `,`'s, and put the arguments to either side of it. If you call several of the same function in a row, it's arguments are all called inside one function, as opposed to nested. 

Here are a few examples:
* `, 2 times 9 plus 3 ,`
* `, 3 plus 9 times 2 ,`
* `, 'Fuck yourself, idiot!' $ 'Fuck' $ 'Fudge' $ 'idiot' $ 'doofus' ,`
* `, 3 times 3 is 9 ? print:'Hello, world! \n' ,`

Note, the order of operations aren't a thing in DeviousYarn. They just confuse. Read infix math like a word problem. 

### Function Definitions
Function definitions are one of the few things done in DeviousYarn through syntax and not via another function, but like all syntax in DeviousYarn, it's just syntactic sugar for a function call anyways.

To define a function, you can pick between any of these ways:

The C and JS inspired way.

```
f(x) = {
    print('Your input was ' x '.\n')
    return:x
}
```

The Ocaml inspired way.

`f(x) = return:sum(x 2)`

The Scheme and Clojure inspired way, aka the 'Real' way.

```
defun{ f(x)
    return:sum(x 2)
}
```

### Setting Variables
Setting variables is much like defining a function. 

To set a variable, you have two main ways:

`pirateSpeak = o:'ahoy!'`

`set { pirateSpeak o:'ahoy!' }`

Additionally, there is also a function which allows you to lazily set variables. What this does, is effectively assigns a function tree to a variable without actually evaluating it, allowing you to evaluate it later when it is called. 

`lazySet { pirateSpeak o:'ahoy!'}`

Now when you call `pirateSpeak`, it prints 'ahoy' and returns it.

# String Literals
As you've seen a bit earlier, DeviousYarn makes strings as easy as 123ABC. (It's funny because alphanumerics)
There are two ways syntactically to write string literals. 

### Double Quotes
A double quote allows you to start a string with a single quotation mark, and end it with a line break or an End of File, like this:
* `"Mr.Jefferson says "Hello" to Jacob's friend.`

### Single Quotes
A single quote allows you to start a string which uses escapes, includes line breaks, and can only be ended by another unescaped single quote, like this:
* `'Mr.Jefferson says "Hello" to Jacob\'s friend.'`