# Hartigan - EM (H-EM) : Improved Expectation Maximization for clustering

This project contains the implementation of the Hartigan-EM algorithm introduced in https://arxiv.org/pdf/2612.28302. 

This brings the features of the Hartigan algorithm (a reweighed version of $k$-means improving the performance of it) to a setting where Expectation--Maximization (EM) would usually be used. 

This generalization helps improve the log-likelihood when EM stalls, which is particularly problematic in high dimensions.

## General idea 

For a likelihood of the form 
$$
\Pi_{i=1}^n p_\theta (x_i,z_i),
$$
where $\theta$ is the shared parameter of interest and $z_i$ is the latent variable associated with the observation $x_i$, 
we propose a new form of update on the classical Evidence Lower Bound, viz. 
$$
F(r,\theta) = \sum_{i=1}^n \mathbb{E}_{z_i\sim r_i} \log p_\theta (x_i,z_i) + H(r_i),
$$
where $H$ is the entropy.
The algorithm, fixing a point $i$,starts from a set of  $r_1, \ldots, r_n$ and updates
$$
r_i^{new} = \arg\max_u \sup_\theta  \mathbb{E}_{z_i\sim u} \log p_\theta (x_i,z_i) + H(u)  \sum_{i\neq j} \mathbb{E}_{z_i\sim r_i} \log p_\theta (x_i,z_i) + H(r_i),
$$
where the maximas are over the acceptable sets. 
After the update of the r_i's, either the global parameter $\theta$ is updated or other $r_j's$ are. 


For the Gaussian case, the maximization problem above can be dealt with via the concave-convex procedure (CCCP). 
See the paper for more details.


## Available code

Currently, a notebook with an implementation for an isotropic Gaussian Mixture Model is available. More to come. 

## Available code

MIT License © 2025 Your Name
