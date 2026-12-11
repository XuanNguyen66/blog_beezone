---
title: Static Linking And Dynamic Linking
---
# Content
1.  Static Linking
1.  Dynamic Linking
## Static Linking

We can think of each object file **(.o)** as a brick. When building a complete program, the linker assembles these bricks together to form an executable.

When building a house, the builder (the linker) gathers all related **.o** files, picks them up one by one, and pieces them together. Consequently, for large projects, the number of these .o files becomes massive and extremely difficult to manage.

To solve the problem of managing a massive number of object files, the system uses archives **(.a)**. In essence, this is simply a collection of multiple .o files bundled together.

For standard functions like printf, scanf, and so on, if each function resided in a separate file, every time we compile a program, we would have to type out excessively long commands to list hundreds of object files required by the linker. This is highly time-consuming and prone to errors.

Conversely, if we choose to merge everything into a single **.o** file, it wastes resources. The linker operates at the file level; if we only use the printf function, but it is bundled in the same **.o** file with thousands of other functions, the linker still has to copy the entire code of that **.o** file into the executable.

The ordering rule for the **linker**: The caller comes before the callee.


-   Example: gcc main.c libx.a. 

-   Since main.o references a symbol in libx.a, libx.a must appear after it.

Static linking is excellent for stable, small-scale systems and perfectly solves the problem of simple deployment. However, it creates difficulties. Suppose hundreds of programs use libc simultaneously; having each executable carry its own private copy of the library is an enormous waste. This led to the birth of shared libraries - dynamic linking.


## Shared Libraries - Dynamic Linking