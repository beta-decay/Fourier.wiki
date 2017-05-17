# Fourier Tutorial

For now, this will be a tutorial, instructing you on how to learn and create Fourier programs starting from the ground up.

## Getting Started

The most important part of writing a Fourier program is deciding which interpreter to use:

 - **http://beta-decay.github.io/editor**: This interpreter is written in Javascript and is updated most often. It has useful tools such as a debugger which outputs the value of the accumulator at each stage and a character reference for working out the ASCII codes of characters.

 - **http://tio.run/nexus/fourier**: This interpreter is written in Python is much less likely to be the current edition of Fourier. There are no Fourier-specific tools available here, but there are some functions which behave differently on Try it Online than on FourIDE

Although Try it Online can be useful in certain circumstances, I tend to use FourIDE. Other options include downloading either the Python or HTML/Javascript files from this Github repo, but they won't be updated automatically.

## What is the accumulator?

The most fundamental concept that you need to understand about Fourier is what the accumulator is. I refer to this often and without it, Fourier would be useless. Anyway, what is the accumulator?

The accumulator is an ever-present global variable which serves as the argument for all functions and all functions set the accumulator to the value of their output. For example, take the function `r`. `r` generates a random number in the range 0 to the value of the accumulator when that function is called. It then sets the accumulator to that random number. I.e. if the accumulator equals 5 when `r` is called, the accumulator could be set to any value between 0 and 5.

To set the value of the accumulator yourself, all you have to do is put a number in the code. For example, the code `17` will set the accumulator to 17. The code `6.14` will set the accumulator to 6.14.

## I/O in Fourier

To take input in Fourier, all you have to do is use the function `I`. The will set the accumulator to the input:

 - If the input is a number, `I` will set the accumulator to that number
 - If the input is a character, `I` will set the accumulator to the ASCII code of that number

As of yet, Fourier cannot take string input since the accumulator is limited to being numerical.

To output something, there are three different methods:

 - `o`: this simply outputs the numerical value of the accumulator
 - `a`: this outputs a single character with the same ASCII code as the value of the accumulator
 - `` `x` ``: any string between a pair of backticks will be output (`` `Hello World` `` will output `Hello World`)

Since the third output method is relatively new, you may not see it used as often as the top two.

## Operations in Fourier

Fourier supports most basic maths operations: `+`, `-`, `*`, `/`, `%`, `P` (to the power of) and `L` (log to the base 10 of). These work almost like normal:

 `12*2+7o`

[**Try it on FourIDE!**](https://beta-decay.github.io/editor/?code=MTIqMis3bw)

Will output `31`. Be warned, however, Fourier does not factor in operator precedence (BODMAS/PEMDAS), so:

 `5*3+8*10o`

[**Try it on FourIDE!**](https://beta-decay.github.io/editor/?code=NSozKzgqMTBv)

Will *not* output `55` but will instead treat the calculation as `((5*3)+8)*10` and output `230`.

Two handy functions in Fourier are `^` and `v`. `^` increments the accumulator by one and `v` decrements the accumulator by one.

## Variables

Variables in Fourier are named using single characters. You must not use built-in function names as variables or you will be thrown a Value Error. To store the value of the accumulator in a variable, you must use `~X` where X is a character of your choosing. To call the variable later and set the accumulator to the value of the variable, you simply type that character `X`. If you have not previously defined that variable, it is initialised to zero.

## Loops

There is one type of loop in Fourier and is used by using brackets, `()`. When the loop first starts, it stores the value of the accumulator at that point as a sort of exit requirement. It will keep repeating the code inside the brackets until the accumulator at the end of the code inside the loop equals the exit requirement.

This means that it is quite easier to set up a for loop:

 ``10(io` `^~i)``

[**Try it on FourIDE!**](https://beta-decay.github.io/editor/?code=MTAoaW9gIGBefmkp)

First of all, the code sets the exit requirement to 10, and then starts the loop. Inside the loop, the value of `i` is printed, then a space is outputted, then `i` is incremented. By the end of the loop, the accumulator is equal to `i`, so when `i` equals 10, the exit requirement the loop exits.

Later, when we cover if statements, we can see how to construct a while loop.