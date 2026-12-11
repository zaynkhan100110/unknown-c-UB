# <h1 align="center">Understanding <b>Undefined Behavior (UB)</b> in C: <br> A `printf()` Experiment</h1>

This experiment demonstrates what can happen when the format specifiers in `printf()` do not match the arguments supplied to it.

The interesting part is that the program may print unexpected numbers, including negative values, and those numbers can change every time the program runs.

## 1. The Program

```c
#include <stdio.h> /* system include */

int main(){        /* function define */
    float vo;      /* define the variable (float) */

    vo = 8 * 8;    /* set the (int value) into the (float) variable */

    printf("confuse : %d \tcorrect : %f\n", vo);

    return 0;      /* return the value */
}                  /* close the function */
```

The calculation itself is correct. The expression `8 * 8` produces the integer value `64`. When assigned to `vo`, that integer is converted into the floating-point value `64.0`.

The problem is in the `printf()` statement:

```c
printf("confuse : %d \tcorrect : %f\n", vo);
```

There are two format specifiers but only one argument.

## 2. Understanding the Format Specifiers

The format string contains:

| Format specifier | Expected argument |
| ---------------- | ----------------- |
| `%d`             | `int`             |
| `%f`             | `double`          |

However, we supplied only one argument:

```c
vo
```

There are two important things to understand here.

**First problem: `%d` expects an `int`, but we supplied a `float` variable.**

When a `float` is passed to a variadic function such as `printf()`, it is automatically promoted to `double`.

So, even though `vo` is declared as `float`, the actual argument passed to `printf()` has type `double`.

**Second problem: `%f` expects a `double`, but we did not supply a second argument.**

The format string requests two arguments, but the function call provides only one.

Therefore, neither conversion has a valid corresponding argument:

- `%d` expects an `int`, but receives a `double` argument instead.
- `%f` expects a `double`, but there is no second argument.

This violates the requirements of `printf()`.



## ScreenShot (using <a href="https://github.com/zaynkhan100110/CyberShot">CyberShot</a>)


![Terminal capture](https://raw.githubusercontent.com/zaynkhan100110/unknown-c-UB/main/unknown-c-UB.png)


## 3. Why Does It Print Unexpected Numbers?

You might see output similar to this (it get's changed every time):

```text
confuse : 97161704      correct : 64.000000
confuse : -1936210888   correct : 64.000000
confuse : 903435528     correct : 64.000000
confuse : 1194923464    correct : 64.000000
confuse : -467156168    correct : 64.000000
```

Why does this happen?

To understand it, we need to know how `printf()` works.

`printf()` is a variadic function. This means it can accept a variable number of arguments.

Unlike an ordinary function with a fixed parameter list, `printf()` relies on its format string to determine how many arguments to retrieve and what types those arguments should have.

For example:

```c
printf("%d", 64);
```

Here, `%d` tells `printf()` to retrieve an `int`.

Likewise:

```c
printf("%f", 64.0);
```

Here, `%f` tells `printf()` to retrieve a `double`.

But in our experiment, the format string asks for an `int` followed by a `double`, while the function call supplies only one `double`.

The program therefore attempts to retrieve arguments that do not match what was actually supplied.

On a typical x86-64 Linux system, integer and floating-point arguments are passed through different register mechanisms.

The supplied `double` is passed as a floating-point argument, while `%d` expects an integer argument that was never provided.

This can result in an unexpected integer being produced.

The exact source of that value depends on the compiler, generated machine code, calling convention, and implementation of the C library.

It is important to understand that this is an implementation-level explanation, not a behavior guaranteed by the C language.

## 4. Why Does the Number Change Every Time?

You might run the program several times and notice that the first number changes.

For example:

```text
Run 1:  97161704
Run 2: -1936210888
Run 3:  903435528
Run 4:  1194923464
Run 5: -467156168
```

The reason is that the program has invoked **Undefined Behavior**.

Undefined Behavior means the C language standard does not specify what the program must do in that situation.

The compiler and runtime environment are not required to produce a particular result.

The observed output can vary depending on factors such as:

- Register and process state.
- Compiler decisions.
- Compiler optimization settings.
- The platform's calling convention.
- The implementation of the C standard library.
- Other details of the execution environment.

This is why the output may change between executions.

It is also possible for the program to behave differently on another computer, compiler, or operating system.

There is no guarantee that it will print an unexpected integer at all.

## 5. Why Can the Number Be Negative?

You may notice that some of the unexpected numbers are negative.

For example:

```text
confuse : -1936210888
```

Why?

The `%d` format specifier tells `printf()` to interpret the corresponding argument as a signed decimal integer.

On common systems, an `int` is 32 bits and uses two's-complement representation.

In that representation, the highest bit distinguishes negative values from non-negative values.

Depending on the bit pattern interpreted as an integer, the result can be positive or negative.

However, remember that our program never supplied the required integer argument.

Therefore, the resulting value is not predictable. We cannot reliably determine which bits will be interpreted or where they came from just by looking at the output.

The negative number is another possible symptom of the undefined behavior.

## 6. But Why Does `%f` Still Print `64.000000`?

This is another interesting part of the experiment.

Even though the first conversion is incorrect, you might consistently see:

```text
correct : 64.000000
```

It may seem like `printf()` successfully found the original `double` value.

However, this does not mean the program is correct.

The `%f` conversion also has no corresponding second argument.

The fact that it appears to print `64.000000` on your machine is merely an observed result of this particular implementation and execution.

**Undefined Behavior means the C standard guarantees neither the first output nor the second output.**

Even if one part of the output appears correct, the entire program is still relying on undefined behavior.

## 7. What Is Undefined Behavior?

Undefined Behavior (UB) occurs when a C program performs an operation for which the C language standard imposes no requirements on the result.

In this experiment, the problem is that the format specifiers do not correctly match the arguments supplied to `printf()`.

The compiler is not required to detect or report this problem.

It might produce a warning, but a program can still compile and execute.

Once undefined behavior occurs, the program's output and execution are not guaranteed.

This does not simply mean that the program reads random memory. Depending on the situation, undefined behavior can produce unexpected output, incorrect calculations, crashes, or other results. The C standard does not require any particular outcome.

## 8. The Important Difference Between `printf()` and `scanf()`

One additional detail worth remembering:

For `printf()`:

- `%d` expects an `int`.
- `%f` expects a `double`.
- `%lf` also expects a `double`.

For `scanf()`:

- `%d` expects an `int *`.
- `%f` expects a `float *`.
- `%lf` expects a `double *`.

The distinction exists because `printf()` receives values, while `scanf()` receives pointers to variables where it should store the input.



### A good review  
from one C community in discord <a href="https://discord.gg/KydfXPfpYK" target="_new">See the community</a> from the user `@minneelyyyy`

It’s because the registers that `printf` will grab an `int` from are different from the ones it will grab a `float` from


this depends on hardware/OS, but assuming x86-64 and Linux, integer arguments will go on the `rdi, rsi, rdx,` … registers, meanwhile floating point arguments go in `float` specific registers `xmm0, xmm1,` …


So when you use `%d` `printf` checks the first register it expects an integer in, which will just have <mark>garbage</mark> in it since it won’t have been initialized. But then with `%f` it checks the first `float` register which correctly contains the right `float` value



## 9. Final Takeaway

This experiment is useful because it demonstrates that C does not automatically protect programmers from incorrect format specifiers or missing variadic arguments.

The program may compile successfully and produce output that looks meaningful, but that does not mean its behavior is valid.

The unexpected integer is not a predictable way to access memory, and the apparently correct floating-point output is not guaranteed.

**The main lessons are:**

1. Always match format specifiers with the actual argument types.
2. Remember that `float` arguments are promoted to `double` when passed to variadic functions such as `printf()`.
3. Every conversion specifier must have a corresponding argument.
4. A successful compilation does not guarantee correct program behavior.
5. Undefined Behavior can produce different results across executions and systems.



The most important lesson is that **a program can appear to work while still being fundamentally incorrect.**
