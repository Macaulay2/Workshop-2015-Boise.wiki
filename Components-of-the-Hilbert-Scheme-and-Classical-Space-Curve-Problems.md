**Components of the Local Hilbert Scheme**

We are making extensive use of the package VersalDeformations in order to establish the number of components of the local Hilbert Scheme of some curves in P^3. Our aim is to create a package that will enable us to detect, at least, a lower bound on the number of smooth components. So far, we have obtained a sound comparison with the examples appearing in the documentation of VersalDeformations.

Our Components package still only contains experimental code.

**Classical constructions for curves in projective space**

We would like to implement methods to describe classical constructions for space curves. For example, let C be a nondegenerate smooth space curve, then we want the equations for
* Secant variety to C (in the Plucker coordinates),
* Curve in the Grassmannian induced by tangent lines to C (in Plucker coordinates). 
* Curve induced by the osculating planes of C.