Below are some idea that I am discussing with myself :^)

## Traits

Lack of class inheritance makes writing code more tiring and more time consuming.
Traits provide a good Solution for this


## nullable basic types

This can be easily on the VM side, each store a bitmap of `null` values and its only set when the register is set to `null`.
There is a special instruction for that in the VM anyway `mv_reg_null` which could be used.

The real question is, does it make sense? It will certainly make error management easier for things like popping an empty array.
