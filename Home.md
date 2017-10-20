Welcome to the microstruktur wiki!

Issues for first release:
- [ ] Scaling issue between diffusivity/diameter/volume fractions for optimization. Is there a better way?
- [ ] How to organize the documentation?
- [ ] Test: Restricted Boundary case VanGelderen cylinder (gaussian phase)?
- [ ] Test: Gamma Distributed cylinders.
- [ ] Implement E1 3D Tensor Model.
- [ ] To avoid local minima when fitting a dataset, it should be possible to give voxel-dependent x0 (for example, to at least orient mu such that the model aligns with the data before fitting the rest). It should therefore also be possible to give x0 for a parameter as an array the same size of the data.

Issues for later release:
- [ ] Analytic gradients in optimization. Can the objective function also pass the Jacobian if analytic gradients are available?
- [ ] Speed up fitting using multi-core processing with multi_processing module.
- [ ] Bingham is currently normalized using spherical mean instead of analytically. The usual hypergeometric function for Bingham distribution needs to take a matrix argument, but does it element-wise.
- [ ] one_dimensional_models module to simply make 1D or 1D+t AxCaliber models.
- [ ] Implement Matrix-Variate Distribution models and DIAMOND (Scherrer).
- [ ] Implement Spherical harmonics as a non-parametric density for micro-environments.

Microstructure models to be included:
- [ ] Axcaliber (with regular and restricted zeppelin alla Novikov)
- [ ] ActiveAx.