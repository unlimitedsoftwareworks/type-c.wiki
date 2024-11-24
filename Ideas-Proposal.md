Below are some idea that I am discussing with myself :^)

## Traits

Lack of class inheritance makes writing code more tiring and more time consuming.
Traits provide a good Solution for this


## nullable basic types

This can be easily on the VM side, each store a bitmap of `null` values and its only set when the register is set to `null`.
There is a special instruction for that in the VM anyway `mv_reg_null` which could be used.

The real question is, does it make sense? It will certainly make error management easier for things like popping an empty array.

## Define methods in classes/interfaces that exhibits same behavior
It is often the case that when overloading operators on classes, we implement the same method twice but with different names:

```tc
type Vec3 = class {
    let x: f32
    let y: f32
    let z: f32

    fn init(x: f32, y: f32, z: f32) {
        self.x = x
        self.y = y
        self.z = z
    }

    fn __add__(v: Vec3) -> Vec3 {
        return Vec3(self.x + v.x, self.y + v.y, self.z + v.z)
    }

    fn add(v: Vec3) -> Vec3 {
        return Vec3(self.x + v.x, self.y + v.y, self.z + v.z)
    }
}
```

This gives developer to options either `v3 = v1 + v2` or `v3 = v1.add(v2)`.

The **proposed solution** is to allow users to enter more than just one name within a function declaration.

```tc
type Vec3 = class {
    let x: f32
    let y: f32
    let z: f32

    fn init(x: f32, y: f32, z: f32) {
        self.x = x
        self.y = y
        self.z = z
    }

    fn __add__, add (v: Vec3) -> Vec3 {
        return Vec3(self.x + v.x, self.y + v.y, self.z + v.z)
    }
}
```

Having this format might allow the compiler to reduce duplicated method and generate only one call for both. (not significant benefit but might be worth)

Also the syntax is up for debate:

```tc
type Vec3 = class {
    /// ...
    fn __add__, add (v: Vec3) -> Vec3 {
        return Vec3(self.x + v.x, self.y + v.y, self.z + v.z)
    }

    fn __add__|add (v: Vec3) -> Vec3 {
        return Vec3(self.x + v.x, self.y + v.y, self.z + v.z)
    }

    fn __add__ = add (v: Vec3) -> Vec3 {
        return Vec3(self.x + v.x, self.y + v.y, self.z + v.z)
    }

    fn __add__ or add (v: Vec3) -> Vec3 {
        return Vec3(self.x + v.x, self.y + v.y, self.z + v.z)
    }
}
```

Or an even more elegant solution to be:

```tc
type Vec3 = class {
    /// ...
    fn add | + (v: Vec3) -> Vec3 {
        return Vec3(self.x + v.x, self.y + v.y, self.z + v.z)
    }

    fn sub | - (v: Vec3) -> Vec3 {
        return Vec3(self.x - v.x, self.y - v.y, self.z - v.z)
    }

    fn mul | * (v: Vec3) -> Vec3 {
        return Vec3(self.x * v.x, self.y * v.y, self.z * v.z)
    }

    // this doesn't look to pretty!
    fn binOr | | ((v: Vec3) -> Vec3 { .. }

    // either does this
    fn binOr | || ((v: Vec3) -> Vec3 { .. }

    // hmm
    fn get | [] ((v: Vec3) -> f32 { .. }

    // hmm
    fn set | []= ((v: Vec3) -> Vec3 { .. }

    // hmm
    fn rshift | >> ((v: Vec3) -> Vec3 { .. }
}
```

But the parser/checker will need to be rewritten.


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
