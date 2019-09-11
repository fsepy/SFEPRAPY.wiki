
## Available Distributions

To set the `fire_load_density` as a constant in the problem definition file:

| PARAMETERS        | Example Case |
| ----------------- | ------------ |
| ⋮                 | ⋮            |
| fire_load_density | 400          |
| ⋮                 | ⋮            |

To set the `fire_load_density` as a stochastic variable ([gumbel_r](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.gumbel_r.html#scipy.stats.gumbel_r) distribution) in the problem definition file:

| PARAMETERS               | Example Case |
| ------------------------ | ------------ |
| ⋮                        | ⋮            |
| fire_load_density:dist   | gumbel_r_    |
| fire_load_density:mean   | 420          |
| fire_load_density:sd     | 127          |
| fire_load_density:ubound | 2000         |
| fire_load_density:lbound | 50           |
| ⋮                        | ⋮            |

A full list of distributions are described in following sections.

### Gumbel distribution (right-skewed)

![](misc/fig/gumbel_r_.png)

`dist`: str
> Set to 'gumbel_r_' for Gumbel Distribution (right-skewed).

`mean`: float
> True mean of the distribution.

`sd`: float
> True Standard Deviation of the distribution.

`ubound`: float
> Upper limit of the sampled values, i.e. the maximum value of the x-axis of a CDF.

`lbound`: float
> Lower limit of the sampled values, i.e. the minimum value of the x-axis of the CDF.

### Lognormal distribution

![](misc/fig/lognorm_.png)

`dist`: str
> Set to 'lognorm_' for Lognormal Distribution.

`mean`: float
> True mean of the distribution.

`sd`: float
> True Standard Deviation of the distribution.

`ubound`: float
> Upper limit of the sampled values, i.e. the maximum value of the x-axis of a CDF.

`lbound`: float
> Lower limit of the sampled values, i.e. the minimum value of the x-axis of the CDF.

### Lognormal distribution (Modified)

![](misc/fig/lognorm_mod_.png)

This distribution gives 1-φ, where φ is a lognormal distribution.

`dist`: str

> Set to 'lognorm_mod_' for the modified lognormal distribution.

`mean`: float
> True mean of the distribution.

`sd`: float
> True Standard Deviation of the distribution.

`ubound`: float
> Upper limit of the sampled values, i.e. the maximum value of the x-axis of a CDF.

`lbound`: float
> Lower limit of the sampled values, i.e. the minimum value of the x-axis of the CDF.

### Normal distribution

![](misc/fig/norm_.png)

`dist`: str
> Set to 'norm_' for Normal Distribution.

`mean`: float
> True mean of the distribution.

`sd`: float
> True Standard Deviation of the distribution.

`ubound`: float
> Upper limit of the sampled values, i.e. the maximum value of the x-axis of a CDF.

`lbound`: float
> Lower limit of the sampled values, i.e. the minimum value of the x-axis of the CDF.

### Uniform distribution

![](misc/fig/uniform_.png)

`dist`: str
> Set to 'uniform_' for uniform distribution.

`ubound`: float
> Upper limit of the values to be sampled, i.e. the maximum value of the x-axis of the distribution's CDF.

`lbound`: float
> Lower limit of the values to be sampled, i.e. the minimum value of the x-axis of the distribution's CDF.