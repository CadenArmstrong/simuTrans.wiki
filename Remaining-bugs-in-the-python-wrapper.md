* **limb darkening coefficients sampling**
 
u1,u2 mapping to q1 and q2 are not correctly implemented for now. 

* **impact parameter sampling**

need to sample in b*b instead of b. 

* **behaviour when using multi threads**

The behaviour of the code when using multi threads need to be evaluated. 
Currently we are not sure how the Emcee part treat the Param class. 