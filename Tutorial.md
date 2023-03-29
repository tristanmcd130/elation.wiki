A quick tutorial on how conk works.

conk is a stack-based [concatenative language](https://en.wikipedia.org/wiki/Concatenative_programming_language). Type values into the interpreter to push them onto the stack:

```
> 1 2 3
[1 2 3]
```

The stack is shown in brackets after each line is run. Aside from numbers, other literal values include quotes, which encompass both lists and functions, and strings.

```
> "Hello world!" [this is both code and data] # this is a comment
["Hello world!" [this is both code and data]]
```

You can define functions with a quote followed by the name of the function prepended with a backslash:

```
> ["Hello world!" println] \hello
[]
> hello
"Hello world!"
[]
```

Non-function variables and local variables are usually frowned upon in other concatenative languages, but they are available in conk:

```
> [5 9 +] \b # function definition, must be a quote
[]
> b
[14]
> 5 :a
[]
> a
[5]
> [:name "Hello " name + println] \say_hello
[]
> "Tristan" say_hello
Hello Tristan
[]
```

Here's the solution to [problem 1 of Project Euler](https://projecteuler.net/problem=1):
`999 iota [[3 % 0 =] [5 % 0 =] bi or] filter sum`