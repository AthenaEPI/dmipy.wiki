Welcome to the microstruktur wiki!

Issues
- [ ] Separate different optimization code in different files for a modular setup.
- [ ] visualize model using graph nodes from optimized parameters -> linked / preset parameters -> input for models -> combined signal. dask uses http://www.graphviz.org/.
- [ ] Implement sparse dictionary fitting using http://spams-devel.gforge.inria.fr/ as in AMICO.
- [ ] deep q-space learning Golkov et al. https://sci-hub.io/10.1109/TMI.2016.2551324
- [ ] Is the MIX estimation of linear parameters influenced by tortuosity?
- [ ] TE in acquisition schemes.
- [ ] Watson/Bingham distribution should actually be used as a distributer instead of hardcoded all examples of watson/bingham combinations. e.g. watson_distributed_model = watson_distribute(models=[stick, zeppelin]). the distributed model should take on the model parameters of the sub-models and have one volume fraction f_intra, so it can take up to 2 models only. Result will be 1) cleaner usage, 2) faster because the distribution is only calculated once for both models, 3) distributed_models will become obsolete, 4) mix will then work properly since the linear parameters are now separated from the nonlinear parameters when there is tortuosity. Think about how to combine gamma_distribution and spherical distributions.  
- [ ] beta as fraction of kappa

Bugs:
- [ ] keyerror in initial condition.

Publication Issues:
- [ ] How to get mipy into nipy?

Low priority issues:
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