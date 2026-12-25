# Hartigan-EM (H-EM) for clustering

This repository contains an implementation of the [Hartigan-EM algorithm](https://arxiv.org/pdf/2612.28302).

In $k$-means, Hartigan's algorithm evaluates the effect of moving one observation from one cluster to another by taking into account how both cluster centers change. H-EM applies the same idea to expectation-maximization (EM). It can improve the observed log-likelihood when EM stalls, particularly in high dimensions.

## General idea

Suppose the complete-data likelihood factorizes over observations as

```math
\prod_{i=1}^n p_\theta(x_i,z_i),
```

where $\theta$ is the shared model parameter and $z_i$ is the latent variable associated with observation $x_i$.

Let $r_i$ be a distribution over $z_i$ and let $H(r_i)$ denote its entropy. The evidence lower bound (ELBO) is

```math
F(r_1,\ldots,r_n;\theta)
= \sum_{i=1}^n \left(
\mathbb{E}_{z_i\sim r_i}\bigl[\log p_\theta(x_i,z_i)\bigr] + H(r_i)
\right).
```

In the E-step, EM updates all the $r_i$ with $\theta$ held fixed. H-EM considers one observation $i$ at a time. For each candidate distribution $u$ replacing $r_i$, it refits $\theta$ using all observations while keeping the other distributions fixed. The resulting update is

```math
r_i^{\mathrm{new}}
\in \underset{u}{\arg\max}\; \sup_{\theta}
F(r_1,\ldots,r_{i-1},u,r_{i+1},\ldots,r_n;\theta).
```

After updating $r_i$, one can either update $\theta$ or proceed to another observation.

For the Gaussian mixture model considered here, the concave-convex procedure (CCCP) can be used to tackle this optimization problem. See the [paper](https://arxiv.org/pdf/2612.28302) for details.

## Available code

The notebook implements H-EM for a Gaussian mixture model with isotropic covariance matrices.

## License

MIT
