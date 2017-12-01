Welcome to the microstruktur wiki!

Framework Issues:
- [ ] To improve familiarity for dipy users we need something like dipy's MultiVoxelFit that returns a CalleableArray Fit class containing the fitted parameters etc per voxel.
- [ ] Separate different optimization code in different files for a modular setup.

Feature Issues:
- [ ] visualize model using graph nodes from optimized parameters -> linked / preset parameters -> input for models -> combined signal. dask uses http://www.graphviz.org/.
- [ ] Implement sparse dictionary fitting using http://spams-devel.gforge.inria.fr/ as in AMICO.
- [ ] Peaks from fitted model parameters.
- [ ] deep q-space learning Golkov et al. https://sci-hub.io/10.1109/TMI.2016.2551324
- [ ] Is the MIX estimation of linear parameters influenced by tortuosity?

Bugs:
- [ ] keyerror in initial condition.
- [ ] Only use nested volume fractions internally. Input/Output fractions should be absolute as in they should add up to one together.

Publication Issues:
- [ ] How to get mipy into nipy?

Low priority issues:
- [ ] Test: What is the restricted boundary case for VanGelderen cylinder (gaussian phase)?
- [ ] I5MultipleCorrelationFunctionApproximation as fifth cylinder model.
- [ ] Put Demian's Sphere (the van gelderen approximzation) code into toolbox as S1 or something...
- [ ] Complete examples of previously proposed models.
- [ ] Python 3 compatibility
- [ ] Only still speed up estimation of spherical harmonics bingham.

Issues for later:
- [ ] Analytic gradients in optimization.
- [ ] Bingham is currently normalized using spherical mean instead of analytically. The implementation of the generalized hyperconfluent function of Matrix argument is required, see http://www-math.mit.edu/~plamen/files/hyper.pdf. This is also of consequence for closed form watson/bingham dispersed stick implementations, see Appendix A in https://sci-hub.io/10.1016/j.neuroimage.2012.01.056.
- [ ] directly estimate bingham / watson in spherical harmonics https://arxiv.org/pdf/1501.04395.pdf
- [ ] Implement Matrix-Variate Distribution models and DIAMOND (Scherrer).
- [ ] Implement Spherical harmonics as a non-parametric density for micro-environments.