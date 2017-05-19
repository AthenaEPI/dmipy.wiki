Welcome to the microstruktur wiki!

TODO for Demian Tomorrow:
- [ ] Figure out if there is a better way to scale the diffusivity for the toolbox.
- [ ] Can a microstructure model give a Jacobian_function() in the same way the objective_function() is given?

Bugs to resolve:
- [ ] Normalization of Bingham distribution: hypergeometric function for Bingham distribution needs to take a matrix argument, but does it element-wise. Bingham is currently wrongly normalized.

To code biophysical models:
- [ ] Extra-Axonal models still restricted zeppelin and Tensor
- [ ] Distribution models still Matrix-Variate (Scherrer)
- [ ] Can spherical harmonics be fitted as a distribution in the optimizer? (as a non-parametric density)

Microstructure models to be included:
- [ ] NODDI-Watson and Bingham using fast exchange as by zhang.
- [ ] DIAMOND (only one matrix-variate compartment with stick and ball)
- [ ] Axcaliber (with regular and restricted zeppelin alla Novikov)
- [ ] ActiveAx.

Biophysical Model illustrations to be included:
- [ ] Illustration Gamma distribution of cylinders