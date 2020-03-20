Some notes from porting a 45 year old C program.

# Origin
An [e-mail thread](https://minnie.tuhs.org/pipermail/tuhs/2020-March/020664.html) came up on HackerNews featuring Doug McIlroy of UNIX fame asking about surprising Unix programs. One of his favorites was `typo`, a program for identifying typos in text files. Dave Horsfall [asked for source](https://minnie.tuhs.org/pipermail/tuhs/2020-March/020680.html) and Rob Pike linked to his own version of it [written in Go](https://github.com/robpike/typo), which also featured [the original v4/5 C code](https://github.com/robpike/typo/tree/master/unix).

Rob mentioned [the difficulty of porting](https://minnie.tuhs.org/pipermail/tuhs/2020-March/020676.html) this program to work on a modern system, stating that this is mostly due to its dependence on the CPU, compiler, and linker in use at the time. The gauntlet had been thrown down.

# Motivation
I enjoy C and am also interested in the history of the language along with the roots of UNIX. The challenge of porting a 45+ year old program seemed like a fun way to connect myself to that history.

# First compilation
A quick browse through the initial source shows a lot of pre-standardized C conventions. Creating a `Makefile` (BSD flavor) for this to ease the process only confirmed this through the variety of errors that were produced.

Many were expected, such as leaving out `int` wherever it would normally be placed, as this was the default type when not specified. The use of the `=-` and `=+` operators I've never seen before either (swapping the characters resolved those errors). The use of `signal(2)` was pretty much the same, but needed to use the macro `SIG_INT` rather than `1` which was the old `func`/`label` to indicate an ignored signal. There was a missing close bracket on the use of `usort`, but copying the pattern used for `sort` was an easy fix.
