Welcome to the microstruktur wiki!

Demian Level Issues:
- [ ] CRITICAL BUG: adding two of the same models into a microstructure model makes it impossible to for the two models to have different parameters. Specifically, the _inverted_parameter_map that is created on line 383 in three_dimensional_models then has the same keys in the dictionary for both models, which overwrites to the last model in the list.
- [ ] When fitting N-dimensional data, implement something like dipy's MultiVoxelFit, which returns a CalleableArray Fit class containing the fitted parameters etc. Important difference with dipy is that I want to have the *multi_processing* module baked into the MultiVoxelFit class.
- [ ] Somehow Paramater fixing needs to be different than parameter linking. It's now impossible to simultaneously impose tortuosity and fix the parallel diffusivity of a Stick/Zeppelin model (as in NODDI) without having to hack it in an ugly way.

Rutger Level Issues:
- [ ] implement standard functions like .predict(mipy_gtab) and .fod(dipy_sphere), as well as Akaike Information Criterion (AIC) and Bayesian information criterion (BIC). 
- [ ] Implement MIX optimization that does not require initial condition and finds global minimum. Sources: [Research paper](https://escholarship.org/uc/item/9mr5b7ww), [matlab code](http://www.cmrr.umn.edu/downloads/mix/), and [current pull request for MIX in dipy](https://github.com/nipy/dipy/pull/1343). The optimization is now only proposed and implemented for specific models, but having this for our completely customizable model approach would be perfect.
- [ ] add brute force optimization to find good starting parameters for gradient-based optimization.
- [ ] How to nicely set a model parameter to just a value?

Low priority issues:
- [ ] Test: What is the restricted boundary case for VanGelderen cylinder (gaussian phase)?
- [ ] I5MultipleCorrelationFunctionApproximation as fifth cylinder model.
- [ ] reorganize python files.. everything under signal models is not very intuitive.
- [ ] nice 1 slice of multishell dataset to illustrate 
- [ ] Put Demian's Sphere (the van gelderen approximzation) code into toolbox as S1 or something...
- [ ] Complete examples of previously proposed models.

Issues for later:
- [ ] Analytic gradients in optimization. Can the objective function also pass the Jacobian if analytic gradients are available?
- [ ] Bingham is currently normalized using spherical mean instead of analytically. The implementation of the generalized hyperconfluent function of Matrix argument is required, see http://www-math.mit.edu/~plamen/files/hyper.pdf. This is also of consequence for closed form watson/bingham dispersed stick implementations, see Appendix A in https://sci-hub.io/10.1016/j.neuroimage.2012.01.056.
- [ ] Implement Matrix-Variate Distribution models and DIAMOND (Scherrer).
- [ ] Implement Spherical harmonics as a non-parametric density for micro-environments.