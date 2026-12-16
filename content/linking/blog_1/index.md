---
title: Compiler Driver, Symbol Resolution And Relocation
---
# Content
1. [Compiler Driver](#compilerdriver)
2. [Symbols and Symbol Table](#symbolsandstable)
1. [Symbol Resolution](#symbolresolution)
1. [Relocation](#relocation)

## Compiler Driver {#compilerdriver}

To transform a .c file into an executable program, the system must proceed through several different phases in the compilation process.

Instead of requiring the user to invoke each of these programs manually, compilation systems provide a compiler driver, such as gcc, to automate all these steps.

1.  Preprocessor - cpp: file prog.c -> prog.i
1.  Compiler - cc1: prog.i -> prog.s
1.  Assembler - as: prog.s ->  prog.o
1.  Linker - ld: executable object file ./prog

```C
int sum(int *a, int n){
    int i, s = 0;
    
    for(i = 0; i < n; i++){
        s += a[i];
    }
    return s;
}
```


```C
int sum(int *a, int n);

int array[2] = {1, 2};

int main(){
    int val = sum(array, 2);

    return val;
}
```

{{< figure src="image1.png" class="my-custom-class" width="100%" >}}


### Use flags:
- gcc -E main.c -o main.i → main.i
- gcc -S main.c -o main.s → main.s
- gcc -c main.c -o main.o → main.o
- gcc main.o sum.o -o prog


{{< figure src="image2.png" class="my-custom-class" width="100%" >}}

{{< figure src="image3.png" class="my-custom-class" width="100%" >}}



## Object File

{{< figure src="image4.png" class="my-custom-class" width="100%" >}}


## Symbols and Symbol Table {#symbolsandstable}

Before the linker can get to work, it needs to know what it has at its disposal; this is where symbols and the symbol table come into play. To easily visualize this, imagine symbols as cooking ingredients.

Functions, global variables, or static variables are the essential ingredients that need to be inventoried, whereas regular local variables are not considered symbols. However, static local variables can still appear in the symbol table because they possess a static storage duration.

So, how does the linker manage this pile of ingredients?
It does so thanks to the Symbol Table (typically located in the .symtab section of an object file). You can think of this as an 'Ingredient Inventory List' attached to each .o file. The structure of this table clearly records:

-   Name: The name of the function or variable.

-   Size: How many bytes the function or variable occupies in memory.

-   Binding/Scope: Whether this ingredient is shared across the entire project (global) or is a specialty meant only for internal use within that file (local - e.g., functions/variables declared with the static keyword).

-   Location (Section & Offset): Which section this ingredient resides in (such as the .text section for code or .data for data) and its exact coordinates within the file.

## Symbol Resolution

Symbol Resolution is the linker's first mechanism to ensure that every function call and variable reference in the source code is linked to its exact corresponding definition.

However, even after determining where each symbol belongs, the .o files still contain many temporary addresses. To finalize these addresses, the linker proceeds with the Relocation step.

## Relocation

During the Assembler step (**prog.s → prog.o**), the assembler does not yet know the final addresses of functions or variables once all .o files are linked together.

Therefore, for locations that reference these symbols, the assembler temporarily leaves placeholder values and generates relocation records to note the spots requiring future updates.

When the linker executes the linking process, it uses information from the symbol table and relocation records to calculate the absolute address of each symbol. It then updates the locations still referencing them. This process is known as Relocation. <br>

----



Up to this point, we have understood how the linker processes the .o files we write ourselves through two steps: **Symbol Resolution** and **Relocation**. However, in practice, we never build everything from scratch. We reuse pre-existing functions such as printf, malloc, or graphics and math libraries provided by third parties.

These collections of pre-defined **.o** files are packaged into libraries. To integrate these libraries into our program, the linker provides us with two solutions featuring completely different operating mechanisms: **Static Linking** and **Dynamic Linking**.

