
# BACE Example

Consider the basic example of a researcher trying to estimate how much a survey respondent values different characteristics of a pen using a discrete choice experiment. In particular, the researcher wants to know how much the ink color and type of pen matter. Each pen is characterized by three characteristics:

* Price
* Ink Color - blue or black
* Pen Type - ballpoint or fountain.

The researcher is interested in estimating how much the individual values having blank ink relative to blue ink and a fountain pen over a ballpoint pen. In a basic discrete choice experiment, the researcher can show the respondent two pens that vary in price, ink color, and type, and ask the respondent to choose her preferred option.

***

### Utility and Likelihood Functions

More formally, we can say that the individual receives utility from each pen. Let X={price, color, type} be the characteristics of a given pen. Let &theta;={-1, &theta;<sub>color</sub>, &theta;<sub>type</sub>} be a vector characterizing an individual's preferences over characteristics. Then the individual's utility from a single pen is given by:

u(X) = X'&theta; + &epsilon;

Importantly, what matters for an individual's decision in a discrete choice experiment is the *difference* in characteristics across the pens. Assume that the pens are identical in all unstated characteristics. The agent chooses between pens A and B with characteristics X<sub>A</sub> and X<sub>B</sub>, respectively. The utility difference between pen B and A is given by:

&Delta;u = u(X<sub>B</sub>) - u(X<sub>A</sub>) = (X<sub>B</sub>-X<sub>A</sub>)'&theta;

For this example, we model the likelihood of choosing A and B using the logit choice model. The probability of choosing pen B given preference parameters &theta; is then given by:

Pr(Choose B | X<sub>A</sub>, X<sub>B</sub>, &theta;) = 1 / (1 + exp(-1 * &mu; * &Delta;u))

where &mu; is a parameter that governs choice consistency for an individual and Pr(Choose A | &Delta;X, &theta;) = 1 - Pr(Choose B | &Delta;X, &theta;). The formula above can be thought of as the likelihood function for this experiment. For two pens with given characteristics, this formula tells the likelihood that an individual chooses each pen if they have preference parameters &Theta;={&theta;, &mu;}. The possible answers we can observe in this case are the individual choosing pen B (1) or pen A (0).

Recall, **the researcher's goal is to estimate &Theta;** efficiently. We have defined the likelihood function but still need to define other BACE components.

***

### Designs

Each `design`=(X<sub>B</sub>-X<sub>A</sub>) in this example will capture the *difference* in characteristics between the two pens. Suppose pens A and B have the following characteristics:

* X<sub>A</sub> = {$2.00, blue, ballpoint} 
* X<sub>B</sub> = {$2.50, black, ballpoint}.

| | Pen A | Pen B |
| --- | --- | --- |
| Price | $2.00 | $2.50 |
| Ink Color | Blue | Black |
| Type | Ballpoint | Ballpoint |

This `design` scenario could be represented by:

`design` = (X<sub>B</sub>-X<sub>A</sub>) = {$2.50 - $2.00, 1*{Black} - 0*{Black}, 0*{Fountain} - 0*{Fountain}}

`design` = {$0.50, 1, 0}

Pen B has a price that is $0.50 higher. Pen B is black while pen A is blue. Both pens have the same pen type. Since we have assumed that individuals care only about the difference in characteristics when choosing a pen, this `design` numerically captures one scenario that we can show to respondents. 

For a second example, consider the `design`={$1.00, 0, -1}. This means that:
* Pen B has a price that is $1.00 higher. 
* Pens A and B have the same ink color. 
* Pen B is ballpoint while Pen A is a fountain pen (0*{Fountain} - 1*{Fountain} = -1).

This scenario could be represented as:

| | Pen A | Pen B |
| --- | --- | --- |
| Price | $2.00 | $3.00 |
| Ink Color | Black| Black |
| Type | Fountain| Ballpoint |

For the case with price and two binary characteristics described here, a possible set of `designs` would look like the cross product of:

* price difference: [0, 0.20, 0.40, 0.60, ..., 5.00]
    * Price can vary in increments of 20 cents for up to $5
* color difference: [1, 0, -1]
    * 1: Pen B = Black and Pen A = Blue
    * 0: Pens A and B are the same color
    * -1: Pen B = Blue and Pen A = Black
* type difference: [1, 0, -1]
    * 1: Pen B = Fountain and Pen A = Ballpoint
    * 0: Pens A and B are the same type.
    * -1: Pen B = Ballpoint and Pen A = Fountain 

***

### Thetas

Finally, the researcher needs to specify a prior distribution over possible preference parameters that respondents might have. We typically normalize the coefficient on price to equal -1. Coefficients on &theta; then tell the WTP for each characteristic relative to the baseline value. In practice, this step can be informed by estimates from prior literature or pilot experiments. In the absence of these, a uniform prior over a generous range of estimates can be used.

Suppose we have a uniform prior that individuals will value Black over Blue ink between -$2 and $2. Then, we could say that &theta;<sub>color</sub> ~ U(-2, 2). Suppose we believe that individuals will value having a fountain pen $1 more on average according to a normal distribution with standard deviation 1. Then &theta;<sub>color</sub> ~ &Nu;(1, 1). Finally, we place a prior distribution over the consistency parameter such that &mu; ~ U(1, 10). This corresponds to an individual choosing a pen that is $0.50 cheaper with identical characteristics 62-99% of the time[^1].

Between rounds, we use a Population Monte Carlo (PMC; Cappé et al. 2004) method to propagate forward a population of particles that represents the posterior distribution. PMC is an adaptive importance sampling technique that can be used for Bayesian inference. This technique is particularly well-suited for our application because it allows for exploration between rounds and can better estimate parameters with low support under the prior distribution. Note, however, that the algorithm can only estimate values that have positive support under the prior distribution. For example, the maximum posterior estimate for how much individuals value black ink will be $2. Alternative methods can be used to estimate WTP ex post, but care should be taken in specifying prior distributions before a full-scale experiment.

***

### Conclusion

The three main components that are required to run BACE are a set of `designs`, prior distributions over preference parameters `thetas`, and a likelihood function that tells P(answer | `designs`, `thetas`) for every possible answer. This section provided an example of what each component could look like for a simple discrete choice experiment. However, BACE can be applied to different frameworks and models of choice; the user simply needs to specify each to these components.

## Implementing Example in Code

This section describes how to implement the example described above. The files for this example are provided in `BACE/example_files/`. The key file is the configuration file, `BACE/example_files/configuration.py`.

***

### Step 1 (Code): Specify Designs

When specifying what designs to use, a user can either specify a pre-determined set of designs to choose from or specify bounds for each design value. If users specify a pre-determined set of designs, then subjects will only receive questions based on elements from that grid. This method can be useful if you have a binary characteristic. If users specify a range of bounds, then the algorithm optimizes over the specified bound for each design parameters.

In this example, we will use a pre-determined set of designs. The user must specify the `designs` object as a numpy array containing all possible `designs` that can be shown to a respondent. The example code below produces the cartesian product of possible values for each characteristic. Note, the price difference is always positive because we allow color and type differences to be negative. 

* price difference (design[0]): [0, 0.20, 0.40, 0.60, ..., 5.00]
* color difference (design[1]): [1, 0, -1]
* type difference (design[2]): [1, 0, -1]

```python
import pandas as pd
import numpy as np
from itertools import product
def generate_designs():

    design_values = [
        np.linspace(0, 5, num=51),
        np.array([1, 0, -1]),
        np.array([1, 0, -1])
    ]

    designs = np.array(list(product(*design_values)))

    return(designs)

designs = generate_designs()
design_bounds=None # Set to None if specifying a pre-determined designs grid.

```

The first 15 rows of `designs` will be:
```
array([[ 0. ,  1. ,  1. ],
       [ 0. ,  1. ,  0. ],
       [ 0. ,  1. , -1. ],
       [ 0. ,  0. ,  1. ],
       [ 0. ,  0. ,  0. ],
       [ 0. ,  0. , -1. ],
       [ 0. , -1. ,  1. ],
       [ 0. , -1. ,  0. ],
       [ 0. , -1. , -1. ],
       [ 0.1,  1. ,  1. ],
       [ 0.1,  1. ,  0. ],
       [ 0.1,  1. , -1. ],
       [ 0.1,  0. ,  1. ],
       [ 0.1,  0. ,  0. ],
       [ 0.1,  0. , -1. ]])
```

Column 1 represents price differences that can be shown to a respondent. Column 2 represents the binary characteristic for displaying color. Column 3 represents the binary characteristic for displaying type.

***

### Step 2 (Code): Specify Prior Distribution Over Thetas

We now want to specify the prior distribution over parameters that will make up `thetas` by specifying `theta_parameters`. Recall, we had:
* &theta;<sub>color</sub> ~ U(-2, 2)
* &theta;<sub>pen_type</sub> ~ &Nu;(1, 1)
* &mu; ~ U(1, 10)

Each element in `theta_parameters` should be a dictionary object that specifies the `name`, `distribution_type`, and `distribution` for each possible parameter that varies. This object is used to sample from the prior distribution and compute importance weights when updating posterior beliefs. For each element, make sure to specify:
* "name": The parameter's name. This will be accessed in `likelihood_pdf()`.
* "distribution_type": "continuous"
* "distribution": Function used to sample from and compute likelihoods from a prior distribution. Standard `scipy.stats` objects should satisfy all requirements, but the user can specify their own prior distribution as long as it contains the required methods. Required methods include:
    - .rvs(size): Draw size random samples from the prior distribution.
    - .pdf(x): Calculates pdf of x given prior distribution.
    - .logpdf(x): Calculates logpdf of x given prior distribution.

The code below specifies the prior distribution for all &theta; parameters in this example.

```python
import scipy.stats

theta_parameters = [
    { "name": "color", "distribution_type": "continuous", "distribution": scipy.stats.uniform(loc=-2, scale=4)}, # U(-2, 2)
    { "name": "pen_type", "distribution_type": "continuous", "distribution": scipy.stats.norm(loc=1, scale=1) }, # N(1, 1)
    { "name": "mu", "distribution_type": "continuous", "distribution": scipy.stats.uniform(loc=1/2, scale=1/2)}, # U(1, 10)
]
```

***

### Step 3 (Code): Specify Answers and Likelihood Function

Finally, specify the pdf of the likelihood function, `likelihood_pdf`. This should return the likelihood of choosing each `answer` given the population of preference parameters, `thetas`, and a given `design`. Assume that `thetas` is a DataFrame with columns that are the same as the keys in `theta_parameters`, and `design` is a single row from the `designs` object produced by `generate_designs_dataframe()`. Assuming that `answers = [0, 1]`, which is standard for a binary choice experiment, we specify the `likelihood_pdf()` for the given problem where the individual chooses according to the logit model.

```python
def likelihood_pdf(answer, thetas, design):
    """
    Returns P(answer | thetas, design)
    For an individual with preference parameters `thetas`, this function outputs the likelihood of observing every possible `answer` for any `design` in `designs`.

    Input:
        `answer`: Must be an element in `answers`.
        `thetas`: DataFrame of preference parameters. This will correspond to the DataFrame generated from `theta_parameters` above. Each parameter has a separate column and can be accessed by name. For example, to access parameter `x`, you can select `thetas['x']`.
        `design`: Single `design`; this corresponds to a single row from `designs`. Each design parameter has a separate column and should be accessed by column index.
    Returns:
        likelihood (float): Likelihood of observing `answer`.

    # Notes: Take care to guarantee likelihood ε [0, 1] for all values of answers/thetas/designs.
    """

    with np.errstate(divide='ignore', over='ignore'):

        # Calculate utility difference
        utility_difference = -1 * design[0] + design[1] * thetas['color'] + design[2] * thetas['pen_type']
        likelihood = 1 / (1 + np.exp(-1 * thetas['mu'] * utility_difference))

    if (answer == 1):
        return likelihood
    else:
        return 1 - likelihood
```

You have now specified all required components in order to run a BACE application for this example. 

***

### Step 4 (Code): Optional Components.

This section describes additional variables that can be specified in `configuration.py`. 

Here, users can specify parameters that govern the Bayesian optimization algorithm. The algorithm works by sampling `n_starting_points` randomly and evaluating the mutual information at these points. For `n_iterations`, the data is fit to a Gaussian process, and the next point is chosen as the one that maximizes the expected improvement. These parameters can be tuned to adjust the computation time for your experiment. Increasing either number will cause the algorithm to consider more questions (improving precision) but will increase computation time.

* `n_starting_points`: Specifies the number of randomly selected initial designs when performing Bayesian optimization.
* `n_iterations`: Specifies the subsequent number of fitting rounds for Bayesian optimization.
* `max_time`: Specifies the maximum time allowed for the Bayesian optimization process. If the algorithm takes longer than `max_time`, then the program returns the `design` that offers the highest gain in mutual information so far.

### Conclusion

In this section, we showed how the basic discrete choice experiment above can be characterized in code. Researchers can adapt `designs`/`design_bounds`, `theta_parameters`, and `likelihood_pdf()` to more complex models. Section 3 provides a walkthrough for setting up and deploying a general BACE application.

[^1]: This calculation is given from the probability of choosing A above. Assume pens A and B have the same ink color and type and pen A is $0.50 cheaper. Then the likelihood of choosing A for a given mu is given by 1 / (1 + exp(-0.5 * &mu;)). When &mu;=1, Pr(A) = 0.62. When &mu; = 10, Pr(A) = 0.99. Higher consistency values correspond to the individual choosing the option with higher utility *more* frequently.