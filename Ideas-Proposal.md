Below are some idea that I am discussing with myself :^)

## nullable basic types

This can be easily on the VM side, each store a bitmap of `null` values and its only set when the register is set to `null`.
There is a special instruction for that in the VM anyway `mv_reg_null` which could be used.

The real question is, does it make sense? It will certainly make error management easier for things like popping an empty array.

## FluidTypes & Improved Type Checking In The Presence Of Generics
Fluid types are to be used exclusively for generics, because generic data types are not resolved until all generics are defined.
Fluid types can help identify issues related with non-generic types such as:

```tc
fn addWithOneToo<T>(x: T, u: u32){
    x = x + 1
    return u.add(x)
}
```

In this case, the type checker will check for the function with `T` as being `Fluid`, meaning it matches with any other type and the result is fluid. Any member/index access on fluid is automatically accepted and the result is fluid. This will help for instance identify the issue of `u.add(x)` because `u: u32`. 

Fluid types are only used when the generic type has no restriction. When it has one (or more), the checker can verify the function for each of possible generic type

```tc
fn add<T: interface {fn __add__(x: T) -> T}>(u: T, v: T){
    return u+v
} 
```
