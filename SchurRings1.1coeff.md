Macaulay2, version 1.7
with packages: ConwayPolynomials, Elimination, IntegralClosure, LLLBases,
               PrimaryDecomposition, ReesAlgebra, TangentCone

i1 : loadPackage("SchurRings")

o1 = SchurRings

o1 : Package

i2 : R=schurRing(QQ,s,4);

i3 : f=s_{3,2,1}^6;

i4 : coefficient(s_{9,9,9,9},f)
stdio:4:1:(3): error: expected polynomial ring