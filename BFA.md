**BFA** is an assembly-like programming language for writing BrainFuck programs more easily. BFA codes are converted to [BVIR](BVIR), then to [BIR](BIR) to be converted to Brainfuck codes, executed or compiled.

Keep tracking of cell allocations, implementing arithmetic operations like div or mod, or writing conditional statements are some of most cumbersome things for BrainFuck coders. The purpose of BFA is to reduce such tasks by providing operators for such tasks.

BFA have some similarty to many assembly languages; BFA codes (assembly) can be translated to BrainFuck codes (machine code) easily, codes can be read by a human, but only a single operation at a time can be done. Variables in BFA can be used like registers in an assembly language. However, unlike an assembly langauge, a single BFA statement may not correspond to a single BrainFuck instruction, and there is an `if` statement and a `while` statement, like BASIC.

## Example

This program receives two numbers of single digit, and print difference of two numbers.

    in A
    in B
    sub A '0'
    sub B '0'
    sub C A B
    add C '0'
    if lt C '0'
      out '-'
      sub C 96 C
    end if
    out C

## Commands
Commands are currently case-insensitive, but it is recommended to write keywords in lowercase.

Each lines are trimmed before being parsed; so indentations are not important.

### Constants and Variables
A constant can be specified in three ways.
* Decimals: `123`
* Hexadecimals: `0x7B`
* ASCII Characters: `"{"` or `'{'`

A variable is identified by `[A-Za-z][A-Za-z0-9_]*`. For example, `Hello`, `A103` or `Foo_bar42` is a valid name for a variable, but `3_14` or `_tmp` is not a valid name. (Variable names using `$`, `.`, or `:`, or variable names starting with `_` might be permitted in future, but currently those names are reserved for compilers or internal use.)

### Arithmetic Operations
`add A B C` means "A = B + C", and `add A B` means "A += B". Constants can be appeared in place of `B` or `C`.

`sub`, `mul`, `div`, and `mod` are defined similarly. (`div` is integer division.)

### Memory Operations
`set A B` means "A = B".

`load A B` set value of `A` to the value stored in the cell of memory with address `B`.

`store A B` set value of the cell of the memory with addres `B` to the value of `A`.

### Branches and Loops
`if`, `while`, and ` can be used to make branches and loops.

`if <condition>` means "if following `<condition>` meet, execute following block". An `if` block's end is denoted by `end` or `end if`. `while` is similar.

There can be various conditions in `<condition>`.

`true`, `false`: always true or false.

`val A`: true if `A` is nonzero.

`not A`: true if `A` is zero.

`lt A B`: true if `A < B`. `le`, `gt`, `ge`, `eq`, `ne` are similar.

### I/O
`in A` inputs a value to `A`.

`out A` printss the value of `A`.

### Memory Allocation Constraints
TBD.