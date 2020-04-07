While Gator is built around support for geometry types, we also require standard types to have Gator be used as a more standard language.  This article documents the standard Gator types, parameterization, and declaring custom types.  Additionally, if we add existential types per [#81](https://github.com/cucapra/linguine/issues/81), the syntax and details of that implementation will be included here.  This article does _not_ detail geometry types or their implementation, for details on that, see this page (TODO: add link to correct page).

The following table outlines the primitives and example literals provided by Gator:

|Primitive|Example Literal|
|---|---|
|`bool`|`true`|
|`int`|`15`|
|`float`|`3.`|
|`string`|`"hello"`|

Custom types in Gator can either extend existing primitives or be declared as external without a backing type.  For example, the following are all valid type declarations and uses:

```
type scalar is float;
declare type long is int;
declare sampler2D;

scalar s = 1.3;
long l = 5;
uniform sampler2D uTexture;
```

Types introduced as `type t1 is t2` have the property that `t1` is a _subtype_ of `t2`.  Additionally, a literal of a given primitive is a subtype of *all* subtypes of that primitive.  This means, for example, that the following behavior holds:

```
type scalar is float;
scalar s = 1.; // Valid since literal float < scalar
float f = s;   // Valid since scalar < float
scalar s2 = f; //Error!  float is not a subtype of scalar
```

Gator also supports arrays of values; all elements must be subtypes of the array type and have a fixed dimension.  For example, we might have the following declarations:

```
int[3] x = [1, 2, 3];
type vec2 is float[2];
vec2 v = [1.2, 1.3];
```