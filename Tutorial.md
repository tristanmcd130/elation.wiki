A quick tutorial on how to use conk and how it works.

# Basics

conk is a stack-based [concatenative language](https://en.wikipedia.org/wiki/Concatenative_programming_language). Run conk.py to open an interpreter. Type values into the interpreter to push them onto the stack:

```
> 1 2 3
[1 2 3]
```

The stack is shown in brackets after each line is run. Aside from numbers, other literal values include quotes, which encompass both lists and functions, and strings.

```
> "Hello world!" [this is both code and data] # this is a comment
["Hello world!" [this is both code and data]]
```

You can define functions with a quote followed by the name of the function prepended with a colon:

```
> ["Hello world!" print] :hello
[]
> hello
"Hello world!"
[]
```

Non-function variables do not exist in conk:

```
> [5 9 +] :b
[]
> b
[14]
> 5 :a
Error: Function definition must be a quote
Call stack: []
[]
> ["Hello " swap + print] :say_hello
[]
> "Tristan" say_hello
Hello Tristan
[]
```

Why don't other kinds of variables exist? In concatenative programming we [name code not values](https://www.concatenative.org/wiki/view/Concatenative%20language/Name%20code%20not%20values).

conk has combinators like a lot of functional languages: map, fold, filter, etc. They are very powerful and allow us to implement the factorial function like this: `[iota 1 [*] foldl] :factorial`

There are also a lot of stack shufflers that are necessary for programming in conk: the usual `swap`, `dup`, `drop`, and `over` from Forth, but also more complicated ones like `dig`, `bury`, and `flip`, taken from Joy. There's also a whole other temporary stack you can interact with using `push`, `pull`, `pop`, and `top`. While I would like to get rid of the temp stack, I think the only other way to be able to implement any seriously deep stack shuffling is to use local variables. Previous versions of conk had local and non-function variables, and I made the conscious decision to get rid of them in order to simplify the language.