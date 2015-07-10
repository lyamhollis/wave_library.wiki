Welcome to the Wave Library!

This project aims to provide an extensive library of modelling data that can be used to test MRE inversion algorithms and other post-processing software.

***
## Geometries
All geometries consist of a cylindrical insert embedded in the centre of an 100 x 80 x 80mm<sup>3</sup> box. In the varying_diameter folders the length of the cylinder is fixed at 100mm, whilst the radius is varied from 5-30mm. In the varying_length folders the radius of the insert is fixed at 10mm whilst the length is varied from 2-100mm.

![](https://github.com/lyamhollis/geometry/blob/master/insert_model.jpg)

_Figure 1: Illustration of the geometry used for these simulations_

***
## Material Properties
The shear modulus of the background has been fixed at 3kPa for all simulations. Meanwhile the shear modulus of the insert has been varied from 4-9kPa. Viscoelastic properties have been defined under the Kelvin-Voigt model of viscoelasticity of 1Pas and the density throughout the model is 1000kg/m<sup>3</sup>.

***
## Data
Displacement data has been taken from 8 time points from 5 central _yz_-planes 1mm apart with a pixel size in each plane of 1 x 1mm<sup>3</sup>. The data has been uploaded in .mat files. Each file contains three 4-D arrays called wx,wy and wz corresponding to displacements in the _x,y_ and _z_ directions respectively. The four dimensions correspond to _x,y,z,t_ meaning that the size of each array is 80 x 80 x 5 x 8.
***
 
![Complex wave image showing displacements in the _z_-direction. The insert in this example has a radius of 10mm, a length of 100mm and a prescribed shear modulus of 9kPa.](https://github.com/lyamhollis/geometry/blob/master/cwz.jpg)

_Figure 2: Complex wave image showing displacements in the z-direction. The insert in this example has a radius of 10mm, a length of 100mm and a prescribed shear modulus of 9kPa._

![Corresponding elastogram for the example wave shown above. Inversion performed using the 3-D direct inversion algorithm.](https://github.com/lyamhollis/geometry/blob/master/elastogram_3d_unfiltered.jpg)

_Figure 3: Corresponding elastogram for the example wave shown above. Inversion performed using the 3-D direct inversion algorithm._