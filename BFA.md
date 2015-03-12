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

### Constants and Variables

### Arithmetic Operations

### Memory Operations

### Branches and Loops