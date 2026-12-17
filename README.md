# Uncertainty-Quantification-in-Diffusion-Coefficients

In this project, I aim to address the misspecification and bias in variance estimates of diffusion
coefficients derived via statistical methods from particle trajectory data. Studies have shown that
diffusion coefficients and their uncertainty can be quantified by applying Bayesian Linear Regression
on a single simulation trajectory, taking a 3-D random walk with fixed step sizes as the model. We
propose a workflow for uncertainty estimation when the particle displacements are much different
from a random walk, taking a model that adaptively switches between a Gaussian Random Walk
and an Empirical Model for variance and covariance estimation, and show that the method can be
used to reduce the bias in variance of the diffusion coefficient estimates.
