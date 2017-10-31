Welcome to the microstruktur wiki!

Issues for first release:
- [ ] How to organize the documentation?
- [ ] Test: What is the restricted boundary case for VanGelderen cylinder (gaussian phase)?
- [ ] How to nicely set a model parameter to just a value?
- [ ] I5MultipleCorrelationFunctionApproximation as fifth cylinder model.
- [ ] reorganize python files.. everything under signal models is not very intuitive.

Issues for later release:
- [ ] Analytic gradients in optimization. Can the objective function also pass the Jacobian if analytic gradients are available?
- [ ] Speed up fitting using multi-core processing with multi_processing module.
- [ ] Bingham is currently normalized using spherical mean instead of analytically. The implementation of the generalized hyperconfluent function of Matrix argument is required, see http://www-math.mit.edu/~plamen/files/hyper.pdf. This is also of consequence for closed form watson/bingham dispersed stick implementations, see Appendix A in https://sci-hub.io/10.1016/j.neuroimage.2012.01.056.
- [ ] one_dimensional_models module to simply make 1D or 1D+t AxCaliber models.
- [ ] Implement Matrix-Variate Distribution models and DIAMOND (Scherrer).
- [ ] Implement Spherical harmonics as a non-parametric density for micro-environments.

Microstructure models to be included:
- [ ] Axcaliber (with regular and restricted zeppelin alla Novikov)
- [ ] ActiveAx.