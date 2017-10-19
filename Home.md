Welcome to the microstruktur wiki!

Issues for first release:
- [ ] Scaling issue between diffusivity/diameter/volume fractions for optimization. Is there a better way?
- [ ] How to organize the documentation?
- [ ] Test: Callaghan cylinder Delta -> inf results in Soderman. But Delta -> 0 does not result in Gaussian... Why?
- [ ] Test: VanGelderen cylinder (gaussian phase). How to test boundary cases?
- [ ] Test: Gamma Distributed cylinders.
- [ ] Implement E1 3D Tensor Model.

Issues for later release:
- [ ] Analytic gradients in optimization. Can the objective function also pass the Jacobian if analytic gradients are available?
- [ ] Speed up fitting using multi-core processing with multi_processing module.
- [ ] Bingham is currently normalized using spherical mean instead of analytically. The usual hypergeometric function for Bingham distribution needs to take a matrix argument, but does it element-wise.
- [ ] When fitting data, reducing chance of local minima by first finding mu with a simple zeppelin fit, which is then used in the more complicated model in the x0 parameter_vector.
- [ ] one_dimensional_models module to simply make 1D or 1D+t AxCaliber models.
- [ ] Implement Matrix-Variate Distribution models and DIAMOND (Scherrer).
- [ ] Implement Spherical harmonics as a non-parametric density for micro-environments.

Microstructure models to be included:
- [ ] Axcaliber (with regular and restricted zeppelin alla Novikov)
- [ ] ActiveAx.