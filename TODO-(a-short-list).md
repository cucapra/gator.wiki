In no particular order:

1. How strict should the type-checking of the language be?  For example, should `x < A; y < B; x + y `typecheck assuming dimensions are correct?  As a follow up question, should `x < A; m : B->B; x * m` typecheck, again assuming correct dimensions?

2. Support for polymorphism.  The motivating example is the existence homogeneous coordinates, which allow mapping between cartesian and projective space for arbitrary elements.  For example, something like `proj<'a of vec3> is vec4` could be interesting (perhaps with better syntax).

3. Transpilation into a WebGL 'main' function for the moment with pre-written boilerplate code.  This should include writing real-world examples in our language as a proof-of-concept and as a way to check that direction is reasonable.

