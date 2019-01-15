## Introduction

While Linguine introduces tags to help manage vector spaces, manipulating data to move between these tags can still be tricky.  In this tutorial, we explore casting using `in` and `as` expressions, when to use these operations, and introduce some detailed rules about how they work.  A longer example of using these to write a lighting model using these operations can be found in `examples/auto_phong/fragment.lgl`.

Casting operations simply take a variable of type `a` and make that data be type `b`.  In C/C++, one might write `a x = …; b y = (b) x;` and in JavaScript one might write `a x = …; b y = <b> x;`.  In Linguine, the above code would be written as `a x = …; b y = x as b;`. As with other languages, using an `as` expression to cast is a **bad** idea and should be avoided whenever possible!  

Linguine's `in` expressions, on the other hand, actually send the data in a given variable to the correct vector space, and function the same as applying the operations yourself.  This means that `in` expressions are actually **safe** to use in regular code, and are immensely helpful when managing vector spaces and transformations.

## In Expressions

So how does Linguine know what operations it can use when transforming data using an `in` expression?  When writing code, it is possible to label matrices (linear operators) and functions as being _canonical_ transformations, allowing Linguine to store these operations for invocation during `in` expression typechecking and compilation.

For a matrix to be canonical, it must transform between two _coordinate systems_, which are linear spaces backed by literal basis vectors.  Coordinate systems in a shader program can be identified as concrete spaces (as opposed to abstract types) that are _closed_ under addition and scalar multiplication -- that is, when you add two vectors of a coordinate system together, you get a vector in that coordinate system.  These coordinate systems are usually what you might expect in a shader program: model space, world space, camera space, etc...

A tag can be labelled as a coordinate space using the keyword `coord`.  Once two tags are labelled as coordinate spaces, matrix operations between them are inferred to be canonical; however, only one such matrix can exist without causing a compiler error.  _Note: this is due to the fact that coordinate spaces are defined by unique basis vectors -- having more than one matrix transformation between two uniquely defined coordinate systems implies that these basis vectors were not unique, which violates the conditions of being a coordinate system and results in a contradiction_.  Altogether, this means we can write the following code:

```
tag coord model is vec3;
tag coord world is vec3;

void main(model aPosition, model->world uView) {
  // Since model and world are coordinate systems, uView is identified as a canonical transformation

  world worldPosition = aPosition in world; // = uView * aPosition
}
```

To transform between some spaces, however, we may need to use non-linear functions.  Such non-linear functions can be written and declared to be canonical using the `canon` keyword.  Functions annotated with the `canon` keyword must follow the following rules:

* Must take exactly 1 argument
* Return type and single argument must be bounded by the generic `vec` type
* A generic return type must be dependent on a generic argument type

With `canon` functions we can now write and use the `homify` function to manage transformations to homogeneous coordinates:

```
tag model is vec3;
tag modelHom is vec4;

declare vec4 vec4(vec3 v, float f); // GLSL-style vector extension

// Using canon, this function is saved as the canonical transformation from model to modelHom
canon modelHom homify(model v) {
  // Note here the use of 'as' expressions to tell the compiler these casts are known to be safe
  return vec4(v as vec3, 1.) as modelHom;
}

void main(model aPosition) {
  modelHom posHom = aPosition in modelHom; // = homify(aPosition)
}
```

A notable addition is that canonical functions can be declared across generic functions and parameterized types.  This feature, coupled with clever parameterized type declarations, allow us to nicely mix the above two examples:

```
tag coord model is vec3;
tag coord world is vec3;
tag coord hom<`t : vec3> is vec4;

declare vec4 vec4(vec3 v, float f); // GLSL-style vector extension

// Note that homify and hom_reduce are stored for ALL `t : vec3
canon hom<`t> homify<`t : vec3>(`t v) { return vec4(v as vec3, 1.) as hom<`t>; }
canon `t hom_reduce<`t : vec3>(hom<`t> v) { return vec3(v as vec4) as `t; }

void main(model aPosition, hom<model>->hom<world> uView) {
  world worldPosition = aPosition in world; // = hom_reduce<world>(uView * homify<model>(aPosition))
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