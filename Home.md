Welcome to the microstruktur wiki!

Issues for first release:
- [ ] Cleanup class inheritance of the modeling framework. The DistributedModel and MultiCompartment model classes should only just aggregate the parameters/scales/ranges etc.
- [ ] peaks with corresponding peak intensities.
- [ ] set_parameter_tortuosity and set_parameter_equality and set_parameter_fixed should be part of distributed and multicompartment framework - instead of set_parameter_links. Also set_custom_parameter_link(function).
- [ ] Finish examples
- [ ] Tests for distributedModel / Watson / Bingham / Gamma
- [ ] Test optimizers
- [ ] self.parameter_scales and self.parameter_ranges are very inefficient functions...
- [ ] put fetch_verdict function to load verdict data and scheme
- [ ] add acquisition_scheme_from_camino_scheme function.
- [ ] Python 3 compatibility
- [ ] replace cvxpy with scipy minimize(method=’SLSQP’).
- [ ] mix should not guess for volume fractions since they are ignored. just add dummy ones with len(self.model.models) in the first line of stochastic_cost_function.
- [ ] pinv to inv in stochastic cost function.
- [ ] replace mean squared error from np.sum(error ** 2 ) to np.dot(error, error)
- [ ] Tests for Gaussian Phase (Demian)

Bugs:
- [ ] keyerror in initial condition.
- [ ] catch for if optimization flag is off but no initial condition is given.

Issues for later:
- [ ] l0.5-norm for mix as in (Zhu, Xinghua, et al. "Model selection and estimation of multi-compartment models in diffusion MRI with a Rician noise model." IPMI. 2013.).
- [ ] find optimal parameters for Ns and NSpherePoints for arbitrary model setup.
- [ ] I5MultipleCorrelationFunctionApproximation as fifth cylinder/sphere model.
- [ ] make bingham and watson both sh-order and sphere dependent (so less points are sampled at lower sh-orders)
- [ ] visualize model using graph nodes from optimized parameters -> linked / preset parameters -> input for models -> combined signal. dask uses http://www.graphviz.org/.
- [ ] Implement sparse dictionary fitting using http://spams-devel.gforge.inria.fr/ as in AMICO.
- [ ] deep q-space learning Golkov et al. https://sci-hub.io/10.1109/TMI.2016.2551324
- [ ] MultiObjectiveMultiCompartmentModel that takes different models that fit different data sets but have linked parameters. Function call should be momc = MultiObjectiveMultiCompartmentModel(models=[model1, model2], parameter_links=[parameter_links]), and then momc.fit(data=[data1, data2], options).
- [ ] Analytic gradients in optimization.
- [ ] Bingham is currently normalized using spherical mean instead of analytically. The implementation of the generalized hyperconfluent function of Matrix argument is required, see http://www-math.mit.edu/~plamen/files/hyper.pdf. This is also of consequence for closed form watson/bingham dispersed stick implementations, see Appendix A in https://sci-hub.io/10.1016/j.neuroimage.2012.01.056.
- [ ] directly estimate bingham / watson in spherical harmonics https://arxiv.org/pdf/1501.04395.pdf
- [ ] Implement Matrix-Variate Distribution models and DIAMOND (Scherrer).
- [ ] Implement Spherical harmonics as a non-parametric density for micro-environments. Can be done using MIX after I implement the distribution class.
### Examples not to be included in first version
- AxCaliber in presence of axon dispersion [unpublished but similar to Zhang at al. 2010]
- AxCaliber with restricted extra-axonal diffusion [Burcaw et al. 2015]
- MC-SMT with restricted extra-axonal diffusion [unpublished]