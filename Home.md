Welcome to the microstruktur wiki!

Issues
- [ ] find optimal parameters for Ns and NSpherePoints for arbitrary model setup.
- [ ] BiophysicalModels, DistributedModels and MultiCompartment models should all inherit the same CompartmentModel class that allows for fitting and simulating of data. The DistributedModel and MultiCompartment model classes should only just aggregate the parameters/scales/ranges etc.
- [ ] CompartmentModel should have fix_parameter function that sets self.parameter of the model to that value and removes it from the self.parameter_ranges/scales/cardinality. should function as model.fix_parameter("parameter", value).
- [ ] MicrostructureModel should be CompartmentModel and clean up.
- [ ] Finish examples
- [ ] Tests for distributedModel / Watson / Bingham / Gamma
- [ ] Tests sphere models
- [ ] Test optimizers
- [ ] rename microstruktur folder to mipy... will require renaming all imports.
- [ ] self.parameter_scales and self.parameter_ranges are very inefficient functions...
- [ ] put fetch_verdict function to load verdict data and scheme
- [ ] add acquisition_scheme_from_camino_scheme function.
- [ ] Just put acquisition scheme and data together as input for fit - instead of now that i give it during MC model creation.

Bugs:
- [ ] keyerror in initial condition.
- [ ] catch for if optimization flag is off but no initial condition is given.
- [ ] probably bug in S4Sphere model

Publication Issues:
- [ ] How to get mipy into nipy?

Low priority issues:
- [ ] visualize model using graph nodes from optimized parameters -> linked / preset parameters -> input for models -> combined signal. dask uses http://www.graphviz.org/.
- [ ] Implement sparse dictionary fitting using http://spams-devel.gforge.inria.fr/ as in AMICO.
- [ ] deep q-space learning Golkov et al. https://sci-hub.io/10.1109/TMI.2016.2551324
- [ ] Test: What is the restricted boundary case for VanGelderen cylinder (gaussian phase)?
- [ ] I5MultipleCorrelationFunctionApproximation as fifth cylinder model.
- [ ] Python 3 compatibility
- [ ] make bingham and watson both sh-order and sphere dependent (so less points are sampled at lower sh-orders)

Issues for later:
- [ ] MultiObjectiveMultiCompartmentModel that takes different models that fit different data sets but have linked parameters. Function call should be momc = MultiObjectiveMultiCompartmentModel(models=[model1, model2], parameter_links=[parameter_links]), and then momc.fit(data=[data1, data2], options).
- [ ] Analytic gradients in optimization.
- [ ] Bingham is currently normalized using spherical mean instead of analytically. The implementation of the generalized hyperconfluent function of Matrix argument is required, see http://www-math.mit.edu/~plamen/files/hyper.pdf. This is also of consequence for closed form watson/bingham dispersed stick implementations, see Appendix A in https://sci-hub.io/10.1016/j.neuroimage.2012.01.056.
- [ ] directly estimate bingham / watson in spherical harmonics https://arxiv.org/pdf/1501.04395.pdf
- [ ] Implement Matrix-Variate Distribution models and DIAMOND (Scherrer).
- [ ] Implement Spherical harmonics as a non-parametric density for micro-environments. Can be done using MIX after I implement the distribution class.