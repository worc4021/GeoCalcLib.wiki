The GeoCalcLib provides five different wrappers to call the LRS routines:

1. `facetEnumeration()` calculates a half space description for the provides vertex/ray description.

2. `vertexEnumeration()`calculates a vertex description for the provided half space description.

3. `inequalityReduction()` produces an irredundant half space description for a polyhedron in half space description.
4. `vertexReduction()` produces an irredundant vertex/ray description of a polyhedron in vertex/ray description.
5. `projectPolyhedron()` does not call a LRS routine, but projects a polyhedron in half space description and returns the result in half space description.