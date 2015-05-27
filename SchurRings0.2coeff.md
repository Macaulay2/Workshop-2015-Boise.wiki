Last login: Wed May 27 08:54:00 on ttys003
Annas-MacBook-Pro:lrcalc-1.2 Barsik$ m2
Macaulay2, version 1.6
with packages: ConwayPolynomials, Elimination, IntegralClosure, LLLBases, PrimaryDecomposition, ReesAlgebra, TangentCone

i1 : loadPackage"SchurRings";

i2 : R = schurRing(s,4);

i3 : coefficient(s_{9,9,9,9}, s_{3,2,1}^6)

o3 = 28601