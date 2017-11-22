Welcome to the microstruktur wiki!

Framework Issues:
- [ ] To improve familiarity for dipy users we need something like dipy's MultiVoxelFit that returns a CalleableArray Fit class containing the fitted parameters etc per voxel.
- [ ] Create parameter_to_parameter_vector that takes missing inputs and uses None's for the missing ones. Same for bool function to impose fixed parameters.
- [ ] Separate different optimization code in different files for a modular setup.
- [ ] possibility to include dask https://github.com/dask/dask-glm/pull/50, http://dask-glm.readthedocs.io/en/latest/api.html#module-dask_glm.estimators.
- [ ] use numba as optional package and compile base math functions (spherical harmonics, dot products).
- [ ] futures.

Feature Issues:
- [ ] visualize model using graph nodes from optimized parameters -> linked / preset parameters -> input for models -> combined signal. dask uses http://www.graphviz.org/.
- [ ] implement standard functions like .predict(mipy_gtab) and .fod(dipy_sphere), as well as Akaike Information Criterion (AIC) and Bayesian information criterion (BIC). 
- [ ] Implement sparse dictionary fitting using http://spams-devel.gforge.inria.fr/ as in AMICO.
- [ ] Peaks from fitted model parameters.
- [ ] deep q-space learning Golkov et al. https://sci-hub.io/10.1109/TMI.2016.2551324
- [ ] Is the MIX estimation of linear parameters influenced by tortuosity?
- [ ] add brute force optimization to find good starting parameters for gradient-based optimization.

Publication Issues:
- [ ] How to get mipy into nipy?

Low priority issues:
- [ ] Test: What is the restricted boundary case for VanGelderen cylinder (gaussian phase)?
- [ ] I5MultipleCorrelationFunctionApproximation as fifth cylinder model.
- [ ] nice 1 slice of multishell dataset to illustrate 
- [ ] Put Demian's Sphere (the van gelderen approximzation) code into toolbox as S1 or something...
- [ ] Complete examples of previously proposed models.
- [ ] Function that outputs the latex equation of the combined microstructure model. Could be useful to check if the links have been made correctly..
- [ ] Python 3 compatibility
- [ ] speed up estimation of spherical harmonics bingham / watson. Sphere function can be precomputed and spherical harmonics order can be dependent on concentration.
- [ ] directly estimate bingham / watson in spherical harmonics https://arxiv.org/pdf/1501.04395.pdf

Issues for later:
- [ ] Analytic gradients in optimization. Can the objective function also pass the Jacobian if analytic gradients are available?
- [ ] Bingham is currently normalized using spherical mean instead of analytically. The implementation of the generalized hyperconfluent function of Matrix argument is required, see http://www-math.mit.edu/~plamen/files/hyper.pdf. This is also of consequence for closed form watson/bingham dispersed stick implementations, see Appendix A in https://sci-hub.io/10.1016/j.neuroimage.2012.01.056.
- [ ] Implement Matrix-Variate Distribution models and DIAMOND (Scherrer).
- [ ] Implement Spherical harmonics as a non-parametric density for micro-environments.