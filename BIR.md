**BIR** is a data structure for storing BrainFuck codes. Instead of working directly with operations of BrainFuck, working with BIR makes interpreting/compiling BrainFuck codes easier and faster.

## Structure

A BIR is a tree, where each node is an length-2 array `[type, data, metadata]`.
`type` is the type of the node.
`data` is data of a node. For example, `>>>>`'s type is `move` and its data is `4`, which denotes that the pointer is moved by `4`.
`metadata` is usually only presented in `block` type.

`bir.root` is the root node of `bir`, which type is always `block`.

### Types of nodes

#### move
Corresponded to series of `>`s or `<`s. `data` describes how much the pointer should move.

#### add
Corresponded to series of `+`s or `-`s. `data` describes how much the value of the cell should be changed.

#### read, write
Corresponded to `.` or `,`. There is no `data`.

#### block
This is a series of BIR nodes. `data` is an array of BIR nodes.

The `metadata` of a block contains a `parent` field, which is the parent block of the current block. Only the root block node lacks a `parent` field.

#### loop
Corresponded to `[]`. `data` is always a block BIR node.

#### debug