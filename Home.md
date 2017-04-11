Welcome to the microstruktur wiki!

TODO:

- [ ] Unify pore length measures across models.
- [ ] Unify the use of Delta or tau in the parameter set.
- [ ] Fitting code for "one voxel"
- [ ] Choose license 

Bugs to resolve:
- [ ] Normalization of Bingham distribution: hypergeometric function for Bingham distribution needs to take a matrix argument, but does it element-wise. Bingham is currently wrongly normalized.
- [ ] How to use relative paths inside the package (for example to the gradient schemes folder)

To code biophysical models:
- [x] All intra-axonal models
- [x] Gamma Distribution
- [ ] Extra-Axonal models still restricted zeppelin and Tensor
- [ ] Distribution models still Matrix-Variate (Scherrer)
- [ ] Can spherical harmonics be fitted as a distribution in the optimizer? (as a non-parametric density)

Explicit microstructure models to be included (only single bundle, no crossings yet):
- [ ] NODDI (using fast exchange as in the paper)
- [x] NODDI (using slow exchange as kaaden et al. [2016] suggests)
- [ ] NODDI Bingham fast and slow exchange.
- [x] Multi-compartment spherical mean technique
- [ ] DIAMOND (only one matrix-variate compartment with stick and ball)
- [ ] Apparent Fiber Density example using dipy CSD implementation
- [x] Ball and Stick
- [ ] Ball and Rackets (Ball and Bingham distribution of Sticks)
- [ ] Axcaliber (with regular and restricted zeppelin alla Novikov)
- [ ] ActiveAx.

Biophysical Model illustrations to be included:
- [x] Illustration of Watson and Bingham (reproduction of Figure in Tariq et al. (2016))
- [x] Reproduction of Barshir paper with cylinder models (but needs more documentation and including legends in the figures etc.)
- [ ] Illustration Gamma distribution of cylinders

Microstructure examples to be included:
- [ ] Example that shows how we generated the Camino synthetic data with all parameters (WU-MINN HCP scheme for now)
- [ ] Loading the camino data for fitting
- [ ] Fitting abovementioned multi-shell models and correlate estimated intra-axonal volume fraction with ground truth