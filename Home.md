Welcome to the microstruktur wiki!

Demian Level Issues:
- [ ] CRITICAL BUG: adding two of the same models into a microstructure model makes it impossible to for the two models to have different parameters. Specifically, the _inverted_parameter_map that is created on line 383 in three_dimensional_models then has the same keys in the dictionary for both models, which overwrites to the last model in the list.
- [ ] CRITICAL BUG: When using more than 2 models the volume fractions are not adding up correctly. Easiest way to see this is that B0 values aren't 1 when simulating data, and its value varies when putting different fractions. 
- [ ] To improve familiarity for dipy users we need something like dipy's MultiVoxelFit that returns a CalleableArray Fit class containing the fitted parameters etc per voxel. But, to save time, how can we automatically bake the *multi_processing* module into the voxel-wise fitting?

Rutger Level Issues:
- [ ] implement standard functions like .predict(mipy_gtab) and .fod(dipy_sphere), as well as Akaike Information Criterion (AIC) and Bayesian information criterion (BIC). 
- [ ] Implement MIX optimization that does not require initial condition and finds global minimum. Sources: [Research paper](https://escholarship.org/uc/item/9mr5b7ww), [matlab code](http://www.cmrr.umn.edu/downloads/mix/), and [current pull request for MIX in dipy](https://github.com/nipy/dipy/pull/1343). Is the estimation of linear parameters influenced by tortuosity? does it require a filter for tortuosity for the first GE optimization?
- [ ] add brute force optimization to find good starting parameters for gradient-based optimization.
- [ ] Somehow Paramater fixing needs to be different than parameter linking. It's now impossible to simultaneously impose tortuosity and fix the parallel diffusivity of a Stick/Zeppelin model (as in NODDI) without having to hack it in an ugly way.

Low priority issues:
- [ ] Test: What is the restricted boundary case for VanGelderen cylinder (gaussian phase)?
- [ ] I5MultipleCorrelationFunctionApproximation as fifth cylinder model.
- [ ] reorganize python files.. everything under signal models is not very intuitive.
- [ ] nice 1 slice of multishell dataset to illustrate 
- [ ] Put Demian's Sphere (the van gelderen approximzation) code into toolbox as S1 or something...
- [ ] Complete examples of previously proposed models.
- [ ] Function that outputs the latex equation of the combined microstructure model. Could be useful to check if the links have been made correctly..
- [ ] speed up estimation of spherical harmonics bingham / watson. Sphere function can be precomputed and spherical harmonics order can be dependent on concentration.

Issues for later:
- [ ] Analytic gradients in optimization. Can the objective function also pass the Jacobian if analytic gradients are available?
- [ ] Bingham is currently normalized using spherical mean instead of analytically. The implementation of the generalized hyperconfluent function of Matrix argument is required, see http://www-math.mit.edu/~plamen/files/hyper.pdf. This is also of consequence for closed form watson/bingham dispersed stick implementations, see Appendix A in https://sci-hub.io/10.1016/j.neuroimage.2012.01.056.
- [ ] Implement Matrix-Variate Distribution models and DIAMOND (Scherrer).
- [ ] Implement Spherical harmonics as a non-parametric density for micro-environments.