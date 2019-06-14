## Introduction

Proper function declarations are a core component of Linguine.  Outside of core arithmetic operations (`+,-,*,/,.*`) and a few accessor functions (`v[1], u.x, ...), every operation done in Linguine is through a function call.  In this tutorial, we will explore how to declare external functions correctly, how generic functions work, and how to use functions with proper typechecking and inference.  A simple outcome of this setup for GLSL can be seen in the first few lines of examples/auto_phong/fragment.lgl (and will later likely be compiled into a standard importable file).

## Constructing the dot product and normalize functions

Consider the essential vector `dot` and `normalize` functions.  We expect that the dot product of two vectors of the same dimension produces a float, and we expect that normalizing a vector produces another vector of that same dimension.  We can write this intuition as a series of overloaded functions as follows:

```
declare float dot(vec2 v1, vec2 v2);
declare float dot(vec3 v1, vec3 v2);
declare float dot(vec4 v1, vec4 v2);

declare vec2 normalize(vec2 v);
declare vec3 normalize(vec3 v);
declare vec4 normalize(vec4 v);
```

These headers allow us to write the following code and have it both typecheck and compile to GLSL correctly:

```
…
float f1 = dot([1., 2.], [2., 3.]);
float f2 = dot([1., 1., 1., 1.], [2., 1., 2., 1.]);
vec3 v = normalize([1., 2., 3.]);
…
```

This is great, but Linguine is a language of tags and vector spaces!  So what happens if we introduce the tags `tag model is vec3; tag world is vec3` at the top of our code?  We would like the following code to typecheck:

```
…
model position = [1., 1., 1.];
model posNorm = normalize(position); //Error!
…
```

## Generic Functions

So what happened?  Examining the type of our `normalize declaration`, namely `vec3 normalize(vec3 v)` shows that applying `normalize` to a 3-dimensional vector always produces the top type `vec3`, not the tag `model`!  We can fix this by updating our declarations to be _generic_ with respect to the incoming vector type.  In the case of the 3-dimensional `normalize` declaration, this results in the following declaration, where `` `t`` can be any subtype of `vec3` (inclusive):

```
declare `t normalize<`t : vec3>(`t v)
```

We can actually take this a step further by using more inclusive generic types.  Linguine supports the following types for generic declarations:

* `vec`  --  Union of `[vec2, vec3, vec4, …]`
* `mat`  --  Union of `[vec2->vec2, vec2->vec3, …, vec3->vec2, vec3->vec3, …]`
* `genType`  --  Union of `[vec, float]`
* No constraint  --  Any type

Note that the "no constraint" type can simply be written by not constraining `` `t``; e.g. the function declaration `` `t id<`t>(`t x) { return x; }``.  These rules allow us to declare `dot` and `normalize` fully generically (and without overloading) to match our intuition as follows:

```
declare float dot<`t : vec>(`t v1, `t v2);
declare `t normalize<`t : vec>(`t v);
```

When invoking these functions now, we need to give the type of `` `t``.  This can be done as follows:

```
model position = [1., 1., 1.];
model posNorm = normalize<model>(position);
float result = dot<model>(position, posNorm);
```

## Generic Inference

When using Linguine, you may have noticed that you don't actually need to write down this generic type when calling standard functions.  This is due to generic type inference -- the compiler can usually guess what type you want to use in generic functions!  Giving types to generic functions is therefore usually optional, and is general useful precisely either when confirming that a function has the type you expect or to 'help out' the type inference for very complicated generic type interactions.  This means that the above code can be written as follows:

```
model position = [1., 1., 1.];
model posNorm = normalize(position); // = normalize<model>(position);
float result = dot(position, posNorm); // = dot<model>(position, posNorm);
```

This type inference interaction will fail, however, in the case of there being no reasonable choice for inferring a type.  Consider the following expected errors (what type would **you** provide to the generic functions?):

```
float bad1 = dot([1., 1., 1.], [1., 1.]); // Error!
model direction = [1., 1., 1.];
world lightDirection = [1., 0., 1.];
float bad2 = dot(direction, lightDirection); // Error!
world bad3 = normalize(direction); // Error!
```

An astute reader might note that `dot(direction, lightDirection)` actually has a type that it can be parameterized with!  In fact, it is possible to write `dot<vec3>(direction, lightDirection)`, which is problematic since this allows us to accidently compute the dot product of two vectors that are in different spaces.  This is prevented in Linguine due to the _strictness condition_, a property that prevents tags from being **implicitly** cast to the top type of that dimension, something that would occur in this example.

## Parameterized Types

Generic functions also give us the ability to reason easily about more complex types and introduce optional stronger types when checking our shader code.  As an example, we usually expect that the dot product only makes geometric sense when applied to two normalized vectors.  To encode this in Linguine, we can introduce the `norm` qualifier to be applied to tags.  More formally, the `norm` type is actually a distinct tag that takes in and qualifies other tags, and can be declared and used as follows:

```
tag world is vec3;
tag norm<`t : vec> is `t; // The declaration of norm as a subtype of what it qualifies

// We declare 'dot' as per our geometric intuition
declare float dot<`t : vec>(norm<`t> v1, norm<`t> v2);
// Note the updated declaration of 'normalize' so we can use it to get the norm qualifier
declare norm<`t> normalize<`t : vec>(`t v);

void main(world vPosition, world vLightPosition) {
  // dot(vPosition, vLightPosition) causes an error -- we need to normalize them first!!
  norm<world> direction = normalize(vPosition);
  norm<world> lightDirection = normalize(vLightPosition);
  // Note that we would write dot<norm<world>>(…) -- however, this nested generic requirement will still be inferred!
  float result = dot(direction, lightDirection);
}
```

## Declaring for APIs

Finally, we will explore how we can use these declarations to adapt Linguine to various linear algebra APIs.  Consider the definitions of the dot product for GLSL and JavaScript.  In GLSL, the `dot` function can operate on any vector or float and produce something with a `float` type.  In JavaScript, on the other hand, the `dot` function can operate on any vector or matrix type!  This means that we want to use a different function declaration for each of these languages.  In particular, the correct declaration of `dot` is as follows:

```
//GLSL
declare float dot<`t : genType>(`t v1, `t v2);

//JavaScript
declare float dot<`t : vec>(`t v1, `t v2);
declare float dot<`t : mat>(`t v1, `t v2);
```