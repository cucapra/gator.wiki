In no particular order:

1. How strict should the type-checking of the language be?  For example, should `x < A; y < B; x + y `typecheck assuming dimensions are correct?  As a follow up question, should `x < A; m : B->B; x * m` typecheck, again assuming correct dimensions?

2. Support for polymorphism.  The motivating example is the existence homogeneous coordinates, which allow mapping between cartesian and projective space for arbitrary elements.  For example, something like `proj<'a of vec3> is vec4` could be interesting (perhaps with better syntax).

3. Transpilation into a WebGL 'main' function for the moment with pre-written boilerplate code.  This should include writing real-world examples in our language as a proof-of-concept and as a way to check that direction is reasonable.

4. Correct/verify the whole transpose thing with column vectors.  In particular, it would seem that `vec3->vec2` is a `mat2x3` with `m:mat2x3*v:vec3=v':vec2`

5. Introduction of a Bottom vector -- making the poset of vector tags a lattice.  There are a few solutions to the problem of ordering vectors and the related ordering of matrices which act on these vectors.  A brief summary of the solutions we have attempted include the following.  We are currently using the third approach, which seems to give a reasonable balance of usability and strictness.  The semantics of this approach still need to be added to the semantics document.
  
* Introducing `Top_n` and `Top_[nxm]` types which are separate from `Vec_n` and `Mat_[nxm]` types so as to allow dimensions to work as types while still restricting tag calculations to remain as tags.  Literals would need to be tagged when entering the tag typing system and are otherwise part of the 'regular' typing system.

* Having `Vec_n` be the top type for tags and requiring explicit downcasting during literal declaration (i.e. `[1., 2., 3.]:color`).  Matrix operations would produce the top Matnxm when otherwise failing, which matches on dimension only but gives no other information.

* Having `Vec_n` be the top type for tags but introducing a bottom type for literals (i.e. `[1.,2.,3.]` has type `Bottom_n`), which makes the vector types into a lattice.  Matrices thus have the bottom type `Vec_n->Bottom_n` at declaration time and have the top type `Bottom_n->Top_m` for appropriate dimension.

6. It turns out that direction vectors should not be affected by translations, which means practically that they are initialized with a `w=0.0` in homogeneous coordinates.  How does this change the type system?  How do we want to handle direction vectors (I guess?) and do we want to manage some sort of type-checking on dimension constructions?
