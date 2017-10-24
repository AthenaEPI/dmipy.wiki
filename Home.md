Welcome to the microstruktur wiki!

Issues for first release:
- [ ] How to organize the documentation?
- [ ] Test: What is the restricted boundary case for VanGelderen cylinder (gaussian phase)?
- [ ] I5MultipleCorrelationFunctionApproximation as fifth cylinder model.
- [ ] simulate_signal() function using x0 as in the fit function.
- [ ] Implement E1 3D Tensor Model...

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