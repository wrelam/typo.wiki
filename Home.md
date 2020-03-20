Some notes from porting a 45 year old C program.

# First compilation
A quick browse through the initial source shows a lot of pre-standardized C conventions. Creating a `Makefile` (BSD flavor) for this to ease the process only confirmed this through the variety of errors that were produced.

Many were expected, such as leaving out `int` wherever it would normally be placed, as this was the default type when not specified. The use of the `=-` and `=+` operators I've never seen before either (swapping the characters resolved those errors). The use of `signal(2)` was pretty much the same, but needed to use the macro `SIG_INT` rather than `1` which was the old `func`/`label` to indicate an ignored signal. There was a missing close bracket on the use of `usort`, but copying the pattern used for `sort` was an easy fix.

# Resources
[UNIX Programmer's Manual, Fifth Edition](https://www.tuhs.org/Archive/Distributions/Research/Dennis_v5/v5man.pdf)
