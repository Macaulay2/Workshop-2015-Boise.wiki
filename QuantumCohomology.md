At least in type A, Belkale, Korff, Stroppel, and others have established a connection between the structure constants of quantum cohomology and fusion rules (which have applications to the rank of conformal blocks).  Recent work of Gibney and Kazanova suggests that in some instances, algorithms in quantum cohomology might perform substantially better than the Kac-Walton algorithm currently used in Swinarski's LieTypes package.  

Some concrete tasks for our group at the workshop include:
(1) create an interface between Macaulay2 and Anders Buchs's Maple programs for quantum cohomology
(2) implement quantum cohomology rings for type A in Macaulay2.  The SchurRings package could be a model for us.  
Maybe not the fastest way is to use quantum Giambelli and quantum Pieri.

Some references on quantum cohomology and its applications to conformal blocks are 

The original paper of Bertram might have all the info that we need: http://arxiv.org/pdf/alg-geom/9410024v2.pdf

This paper of Anders Buch contains simpler proofs of the original formulas of Bertram, http://home.math.au.dk/abuch/papers/qschub.pdf

The numbers that we would want to compute is given in section 3.2 of the paper by Belkale, Gibney and Mukhopadhyay: http://arxiv.org/pdf/1308.4906v4.pdf



To Do:

1) In ConformalBlocks package check that the total weight is in the root lattice before doing any computations


2) Fix coefficients in SchurRings [[SchurRings 1.1 Example | SchurRings1.1coeff]]