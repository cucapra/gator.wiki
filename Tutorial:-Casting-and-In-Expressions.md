## Introduction

While Linguine introduces geometry types to help manage schemes and reference frames, manipulating data to move between these spaces can still be tricky.  In this tutorial, we explore casting using `in` and `as!` expressions, when to use these operations, and introduce some detailed rules about how they work.  A longer example of using these to write a lighting model using these operations can be found in `examples/auto_phong/fragment.lgl`.

Casting operations simply take a variable of type `a` and make that data be type `b`.  In C/C++, one might write `a x = …; b y = (b) x;` and in JavaScript one might write `a x = …; b y = <b> x;`.  In Linguine, the above code would be written as `a x = …; b y = x as! b;`. As with other languages, using an `as!` expression to cast is a **bad** idea and should be avoided whenever possible (hence the exclamation mark)!  

## In Expressions

Linguine's `in` expressions, on the other hand, actually send the data in a given variable to the correct scheme and/or reference frame, and function the same as applying the operations yourself.  This means that `in` expressions are actually **safe** to use in regular code, and are immensely helpful when managing frames and transformations.

Since `in` expressions must preserve the geometric object, we simplify the syntax to require that the user only writes the target frame and/or the target scheme.  For example, we might send a position `pos` to the world frame with `pos in world` or to homogeneous coordinates with `pos in hom`.  

So how does Linguine know what operations it can use when transforming data using an `in` expression?  When writing code, it is possible to label functions and data such as matrices (linear operators) as being _canonical_ transformations, allowing Linguine to store these operations for invocation during `in` expression typechecking and compilation.

With `canon` functions we can, for example, write and use the `homify` function to manage transformations to homogeneous coordinates for vectors in the model reference frame:

```
type vec3 is float[3];
type vec4 is float[4];
... // Standard declarations of cartesian and homogeneous coordinates
declare vec4 vec4(float[3] v, float f); // GLSL-style vector extension

frame model has dimension 3;

canon hom<model>.vector homify(cart3<model>.vector v) {
  // Note here the use of 'as!' expressions to tell the compiler these casts are known to be safe
  return vec4(v as! vec3, 1.) as! hom<model>.vector;
}

void main(cart3<model>.vector aPosition) {
  auto posHom = aPosition in hom; // = homify(aPosition)
}
```

A notable feature is that canonical functions can be declared across generic functions and parameterized types.  For example, we can nicely extend `homify` to work across any reference frame:

```
... // Declarations as above 
with frame(3) T:
canon hom<T>.vector homify(cart3<T>.vector v) {
  return vec4(v as! vec3, 1.) as! hom<T>.vector;
}

void main(cart3<model>.vector aPosition) {
  auto posHom = aPosition in hom; // = homify<model>(aPosition)
}
```

Functions annotated with the `canon` keyword must follow the following rules:

* Must take exactly 1 non-canonical argument
* Return type and single argument must be bounded by the generic `vec` type
* A generic return type must be dependent on a generic argument type

So what might a canonical argument look like?  Sometimes it is necessary to include another variable in an operation, such as including a matrix when transforming between frames using matrix multiplication.  To capture this behavior, arguments to a function can be given the `canon` keyword, which simply means that the given argument _may_ be canonical, and selected by inferred operations during `in` expression translation.  Valid variables are labelled with `canon`.  For example, we can define matrix multiplication to transform between the model and world frames for points:

```
... // Standard definitions

with frame(3) r:
scheme cart3 : geometry {
 object point is float[3];
 with frame(3) r2:
 object transformation is float[3][3];
 ...
 with frame(3) r2:
 canon this<r2>.point *(canon this<r2>.transformation m, point p) {
  return (m as! mat3 * p as! vec3) as! this<r2>.point;
 }
}

frame model has dimension 3;
frame world has dimension 3;

void main(cart3<model>.position aPosition, canon cart3<model>.transformation<world> uView) {
  auto worldPosition = aPosition in world; // = uView * aPosition
}
```

## Restrictions

Sometimes using `in` and `as` expressions simply isn't possible or produces unexpected behavior.  In this section, we explore errors that can arise using these expressions and some rules about how `in` expressions decide behavior.

Since vector dimensions are well-defined in Linguine, a user cannot use `as` expressions to cast between these types.  Specifically, `as` expressions only allow casting between vector types with the same dimension, transformation types with the same underlying matrix dimensions, and between floats/ints.  Any other cast using `as` will result in an error.

Since `in` expressions can change the dimension of a vector as a result of a function call, `in` expressions are not constrained by the same requirements as `as` expressions.  The following requirements are enforced by the typechecker when writing the expression `x in b` for variable `x` of type `a` and type `b`:

* `x` must be a vector of some dimension (`x < vec`)
* There must be a canonical, unambiguous path from `a` to `b`

What is meant by an unambiguous path (or rather, what could be an ambiguous path)?  As an example, consider the following code:

```
tag model is vec3;
tag world is vec3;

canon world toWorld<`t : vec3>(`t v) { … } 
canon world modelToWorld<`t : model>(`t v) { … }

void main(model aPosition) {
  world fail = aPosition in world; // Error!
}
```

In this code, it is equally reasonable to replace `aPosition in world` with either `toWorld<model>(aPosition)` or `modelToWorld<model>(aPosition)`, thus this code would produce an error.  Some cases with multiple choices, however, are easier to decide.  In our earlier example, for instance, it is technically possible to reach world using `homify` and `reduce_hom` over and over; using code such as `hom_reduce(homify(hom_reduce(homify(…)))`.  Clearly, extra steps like this are redundant; as such, Linguine attempts to resolve ambiguity with `in` expression paths by first taking the shortest route.  Additionally, for a given function step, the following tie breakers resolve **which** matrix or function to use (listed in order of priority):

* Matrices are selected over functions
* Functions which minimize the number of generic parameters
* Functions which minimize the number of upcasts from the current type (the tightest bounding function)

If all of these tie breakers are equal between two given choices for a single step, the typechecker will fail, indicating that an ambiguous route was discovered.

Finally, it is the responsibility of the user to ensure that each resolvable (unambiguously chosen) _path_ that could be taken by `in` expressions is mathematically equivalent.  With coordinate systems, for instance, it should be taken as an unenforceable invariant that canonical matrix transformations are composable to the direct matrix transformation.  _Note: this constraint is not always easy to understand and can lead to some unexpected behavior.  In essence, this policy is still an area of active exploration, and I would appreciate an insight on how to better handle potentially ambiguous cases in a flexible way that is intuitive to a user_