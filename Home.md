## Flow
![Flow Diagram](https://i.imgur.com/64aHFfY.png)

(Dotted lines are planned/currently implementing.)

* [BIR](BIR) is the internal representation of a BrainFuck source code. Multiple `+`, `-`, `>`, `<`s are condensed to a single instruction.

* [BMIR](BMIR) is the internal representation of a [BrainFuck macro](http://www.cs.tufts.edu/~couch/bfmacro/bfmacro/) code. BrainFuck macro is an easy-to-use language which can be translated to BrainFuck easily.

* [BVIR](BVIR) is the internal representation of a [BFA](BFA) code, where BFA is a language looks like Assembly or Basic.