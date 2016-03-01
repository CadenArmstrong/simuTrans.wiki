# A brief description on the model and the implementation 

**Assumptions:**

Star has a shape of oblate sphere, with the equator radius Req larger than polar radius Rpole. 

The shape of the star is defined by the following parameters:

**star_f** : the flattening parameter of the star, f=1-Rpole/Req


The position between the star and planet orbit is defined by the following parameters: 

**φ** : the angle between the stellar spin with sky plane.

**λ** : the angle between the planet orbit and the projected stellar spin on the sky plane.

**b** : the impact parameter of the planet, distance from the centre of the star (on sky plane) 
to the planet orbit is Rpole*b.

The degree of gravity darkening effect is controlled by the following parameters. 

**β** : the gravity darkening parameter, 
``T/Tpole = pow(g/gpole, beta)  ``

**geffroteq** : the effective gravity due to rotation at equator in units of gravity at pole,

``geffroteq=pow(Ω,2)*pow(Req,3)*pow((1-f),2)/G/Mstar``, Ω is the rotational rate of the star, G is the gravitational constant, Mstar is stellar mass.  



