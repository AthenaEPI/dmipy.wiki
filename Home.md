Welcome to the microstruktur wiki!

Issues
- [ ] Separate different optimization code in different files for a modular setup.
- [ ] find optimal parameters for Ns and NSpherePoints for arbitrary model setup.
- [ ] Remove microstructure model class inheritance from blocks. should be only on Multicompartment model.
- [ ] clean up MicrostructureModel.
- [ ] Finish examples
- [ ] Tests for distributedModel
- [ ] Tests sphere models
- [ ] put distributions in separate folder
- [ ] rename microstruktur folder to mipy... will require renaming all imports.
- [ ] self.parameter_scales and self.parameter_ranges are very inefficient functions...

Bugs:
- [ ] keyerror in initial condition.
- [ ] catch for if optimization flag is off but no initial condition is given.
- [ ] error in axcaliber scheme when bshell distance is very low. This is probably essential to make a "correct" acquisition scheme to do dispersed axcaliber: basically each "shell" should be just be points with exactly the same gradient strength and diffusion times. Shouldn't actually be that bad since the distribution is only computed once in the DistributedModel.
- [ ] probably bug in S4Sphere model

Publication Issues:
- [ ] How to get mipy into nipy?

Low priority issues:
- [ ] visualize model using graph nodes from optimized parameters -> linked / preset parameters -> input for models -> combined signal. dask uses http://www.graphviz.org/.
- [ ] Implement sparse dictionary fitting using http://spams-devel.gforge.inria.fr/ as in AMICO.
- [ ] deep q-space learning Golkov et al. https://sci-hub.io/10.1109/TMI.2016.2551324
- [ ] Test: What is the restricted boundary case for VanGelderen cylinder (gaussian phase)?
- [ ] I5MultipleCorrelationFunctionApproximation as fifth cylinder model.
- [ ] Put Demian's Sphere (the van gelderen approximzation) code into toolbox as S1 or something...
- [ ] Python 3 compatibility
- [ ] make bingham and watson both sh-order and sphere dependent (so less points are sampled at lower sh-orders)

Issues for later:
- [ ] Analytic gradients in optimization.
- [ ] Bingham is currently normalized using spherical mean instead of analytically. The implementation of the generalized hyperconfluent function of Matrix argument is required, see http://www-math.mit.edu/~plamen/files/hyper.pdf. This is also of consequence for closed form watson/bingham dispersed stick implementations, see Appendix A in https://sci-hub.io/10.1016/j.neuroimage.2012.01.056.
- [ ] directly estimate bingham / watson in spherical harmonics https://arxiv.org/pdf/1501.04395.pdf
- [ ] Implement Matrix-Variate Distribution models and DIAMOND (Scherrer).
- [ ] Implement Spherical harmonics as a non-parametric density for micro-environments. Can be done using MIX after I implement the distribution class.