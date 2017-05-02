Welcome to the microstruktur wiki!

TODO for Demian Tomorrow:
- [ ] Figure out if there is a better way to scale the diffusivity for the toolbox.
- [ ] Illustrate in the Succinct example how to properly fix a parameter to some value in the parameter_links. I've been hacking but it looks ugly.
- [ ] I'm now generating AxCaliber (perpendicular) data with camino. I want to use your previous code at the bottom of three_dimensional_models to make axcaliber-type models (e.g. gamma-distributed set of cylinders of some model and a ball). How can we combine your q/Delta/delta-based models with the b-value-based models? Can you make a simple example where you make a simple axcaliber model using the toolbox?
- [ ] Unify pore length measures across models. (related to the one above)
- [ ] Unify the use of Delta or tau in the parameter set. (related to the one above)
- [ ] Why do the data files that I upload include in the project not move to the pkg folder on my computer when I do the python setup.py install? If that works I can make all the example relative so they function.

Bugs to resolve:

Lower Priority stuff:
- [ ] Choose license 

Bugs to resolve:
- [ ] Normalization of Bingham distribution: hypergeometric function for Bingham distribution needs to take a matrix argument, but does it element-wise. Bingham is currently wrongly normalized.

To code biophysical models:
- [ ] Extra-Axonal models still restricted zeppelin and Tensor
- [ ] Distribution models still Matrix-Variate (Scherrer)
- [ ] Can spherical harmonics be fitted as a distribution in the optimizer? (as a non-parametric density)

Explicit microstructure models to be included (only single bundle, no crossings yet):
- [ ] NODDI (using fast exchange as in the paper)
- [x] NODDI (using slow exchange as kaaden et al. [2016] suggests)
- [ ] NODDI Bingham fast and slow exchange.
- [x] Multi-compartment spherical mean technique
- [ ] DIAMOND (only one matrix-variate compartment with stick and ball)
- [x] Apparent Fiber Density example using dipy CSD implementation
- [x] Ball and Stick
- [x] Ball and Rackets (Ball and Bingham distribution of Sticks)
- [ ] Axcaliber (with regular and restricted zeppelin alla Novikov)
- [ ] ActiveAx.

Biophysical Model illustrations to be included:
- [x] Illustration of Watson and Bingham (reproduction of Figure in Tariq et al. (2016))
- [x] Reproduction of Barshir paper with cylinder models (but needs more documentation and including legends in the figures etc.)
- [ ] Illustration Gamma distribution of cylinders

Microstructure examples to be included:
- [x] Example that shows how we generated the Camino synthetic data with all parameters (WU-MINN HCP scheme for now)
- [x] Loading the camino data for fitting
- [x] Fitting abovementioned multi-shell models and correlate estimated intra-axonal volume fraction with ground truth