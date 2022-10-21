In this section, you will learn how to update the required components to set up your BACE application for your specific experiment.

## Model Components

The key file that will govern the details of your BACE experiment is `BACE/user/configuration.py`. In this section, we will walk through the required components that must be changed to specify your BACE application. For a detailed walkthrough with an example, see [[2—Discrete Choice Example]] in the Wiki. For a more detailed explanation of the mathematical foundations of BACE and examples, see [Drake, Payró, Thakral, and Tô](https://www.dropbox.com/s/okd86p6c02nfxev/bace.pdf?dl=0) (2022).

The user will specify code that will be used to generate four objects of interest:
* `theta_parameters`: Each element provides the name and prior distribution that characterize every parameter of interest. These will be used to sample a DataFrame `thetas` of preference parameters to estimate the posterior distribution. Each row in `thetas` corresponds to a vector of preference parameters that the researcher is interested in estimating.
* The design space: To do this, users can either specify a pre-determined grid of designs directly or specify a continuous design space.
    * Predetermined grid of designs - Specify `designs` as a `numpy.ndarray` object where each row is a potential `design` that can be shown to users. If using a predetermined grid, set `design_bounds=None`.
    * Continuous design space - Specify `design_bounds` as a Nx2 `numpy.ndarray` where each row j specifies the lower and upper bound for design parameter j. If using a continuous design space, specify `designs=None`.
* `answers`: An array where each element is a possible answer to a `design`. Currently, all elements in answers must be integers. For a discrete choice experiment with two options, this will typically be `[0, 1]`, ie. the individual chooses one option or the other. 
* `likelihood_pdf(answer, thetas, design)`: This is a key function that tells the likelihood of choosing each `answer` in `answers` given the `design` that is asked and a vector of preference parameters, `theta`. `likelihood_pdf(answer, thetas, design)` should return the P(`answer` | `thetas`, `design`) for every `answer` in `answers`.

These four components are required and will characterize your BACE application. To help with understanding, consider the simple example of a researcher trying to estimate how much a respondent values different characteristics of a pen described in [[2—Discrete Choice Example]].

***

### Specify Designs

The researcher will begin by specifying the design space. Users have two options:

* Specify a pre-determined grid of designs.
* Specify a continuous design space.

These two options are explained below.

#### Predetermined Grid of Designs

If researchers know a specific range of values that they want to ask or have discrete design characteristics, then they can specify a predetermined grid of designs. This `designs` object should be a `numpy.ndarray` where each row represents a potential `design` that can be shown to a respondent. 

For example, suppose you want to estimate an individual's willingness-to-pay for a single attribute. This can be done by having the respondent choose between two different options. One option (Base Option) has a base price. The other option (Attribute Option) has the attribute and a different price. Each `design` captures the difference in price between the Attribute and Base options. The `designs` table should then capture possible differences in price that can be assigned to the Attribute option. For example, the price for the Attribute Option could be between $5 higher and $5 lower than the Base Option in increments of $1. The user would then specify the code below to capture this scenario. Code for this example is shown below. When specifying a predetermined grid of `designs`, make sure to set `design_bounds=None`.

```python
import numpy as np

designs = np.arange(start=-5, stop=6) # [-5, -4, -3, ..., 4, 5]
design_bounds=None
```

This type of design space is useful if you have a good idea of the questions that you want to ask and/or have discrete question values that you will show to respondents.

#### Continuous Design Space

Alternatively, individuals can specify a continuous design space. For example, a researcher may be interested in estimating willingness-to-pay for a single attribute. Instead of asking only integer values like the example above, suppose the researcher wanted to ask any value between -$5 and $5. Then the researcher specifies a `numpy` array of bounds for the price difference. When specifying a continuous design space, set `designs=None`. Code for this example is shown below.

```python
import numpy as np

designs=None
design_bounds = np.array([
    [-5, 5] # Price difference between -$5 and $5

])
```

This option is useful if the researcher has a continuous range of values that they can ask the respondent instead of discrete design characteristics. A continuous design space is also preferred when the number of design parameters is high.

For a second example, suppose a researcher is interested in showing `designs` that vary along two characteristics: the difference in price (`design[0]`) and the likelihood that an event happens (`design[1]`). The price difference can range between -$5 and $5 while the likelihood can take on any value between 0 and 1. The code for this design space would be shown below.

```python
import numpy as np

designs=None
design_bounds = np.array([
    [-5, 5], # Price difference between -$5 and $5
    [0, 1] #likelihood an event happens between 0 and 1
])
```

If a particular design characteristic should be left unbounded, then the researcher should specify bounds as `[-np.Inf, np.Inf]` for that parameter. 
### Specify Thetas

Next, the researcher will specify a prior over all preference parameters that will make up `thetas`. Each element in `theta_parameters` should be a dictionary object that specifies the `name`, `distribution_type`, and `distribution` for each possible parameter that varies. This object is used to sample from the prior distribution and compute importance weights when updating posterior beliefs. For each element, make sure to specify:
* "name": The parameter's name. This will be accessed in `likelihood_pdf()`.
* "distribution_type": "continuous"
* "distribution": Function used to sample from and compute likelihoods from a prior distribution. Standard `scipy.stats` objects should satisfy all requirements, but the user can specify their own prior distribution as long as it contains the required methods. Required methods include:
    - .rvs(size): Draw size random samples from the prior distribution.
    - .pdf(x): Calculates pdf of x given prior distribution.
    - .logpdf(x): Calculates logpdf of x given prior distribution.

The code below specifies the prior distribution for all &theta; parameters in this example.

For example, suppose based on a previous research study we believe that individuals value the attribute provided in Attribute Option $1 on average. The research could assume that the `wtp_attribute` is distributed normally with mean 1 and standard deviation 1. Ie, &theta; ~ &Nu;(1, 1). Suppose we also want to model that the individual makes mistakes. One way to capture this would be to assume that the individual chooses correctly with probability `p` and chooses randomly with probability `1-p`. The researcher could place a prior distribution over `p` and estimate this parameter. For example, the research could assume that `p` is distributed uniformly on the interval [1/2, 1]. This scenario would be represented by the code below:

```python
theta_parameters = [
    { 
        "name": "wtp_attribute", 
        "distribution_type": "continuous", 
        "distribution": scipy.stats.norm(loc=1, scale=1) #N(1, 1)
        }, 
    { 
        "name": "p", 
        "distribution_type": "continuous", 
        "distribution": scipy.stats.uniform(loc=1/2, scale=1/2) # U(1/2, 1)
        }, 
]
```

***

### Specify Likelihood Function

Finally, specify `answers` and `likelihood_pdf()`. `answers` is an array that represents the possible answers you can observe to each question. For a binary discrete choice experiment, this is simply 1 or 0. Right now, `answers` must be discrete integers but can handle more than two options.

```python
answers = [0, 1]
```

Finally, specify the pdf of the likelihood function, `likelihood_pdf`. This should return the likelihood of choosing each `answer` given the population of preference parameters, `thetas`, and a given `design`.

It takes as input:

* `answer` - Must be an element in `answers`.
* `thetas` - DataFrame of preference parameters. This will correspond to the DataFrame generated from `theta_parameters` above. Each parameter has a separate column and can be accessed by name. For example, to access parameter `wtp_attribute`, you can select `thetas['wtp_attribute']`.
* `design` - Single `design`; this corresponds to a single row from `designs`. Each design parameter has a separate column that can be accessed by its index.

This function then returns the probability of selecting `answer` given preference parameters `thetas` when asked a given `design`. For example, in our running example, the individual chooses between Base Option and Attribute Option. The latter option has a different price but also has the attribute of interest. The individual prefers Attribute Option if her WTP for the attribute (`thetas['wtp_attribute']`) is larger than the price difference (`design[0]`). The individual chooses her preferred option with probability `thetas['p']`and chooses randomly with probability `1-thetas['p']`. The likelihood_pdf would then be captured by:

```python

# Two discrete choices
answers = [0, 1]

def likelihood_pdf(answer, thetas, design):
    """
    Returns P(answer | thetas, design)
    For an individual with preference parameters `thetas`, this function outputs the likelihood of observing every possible `answer` for any `design` in `designs`.

    Input:
        `answer`: Must be an element in `answers`.
        `thetas`: DataFrame of preference parameters. This will correspond to the DataFrame generated from `theta_parameters` above. Each parameter has a separate column and can be accessed by name. For example, to access parameter `x`, you can select `thetas['x']`.
        `design`: Single `design`; this corresponds to a single row from `designs`. Each design parameter has a separate column and can be accessed by name. For example, to access the `alpha` design parameter, you can type `design['alpha']`.
    Returns:
        likelihood (float): Likelihood of observing `answer`.

    # Notes: Take care to guarantee likelihood ε [0, 1] for all values of answers/thetas/designs.
    """

    utility_difference = thetas['wtp_attribute']  - design[0]    
    likelihood_attribute_option = (utility_difference > 0) * thetas['p'] + (1/2) * ( 1 - thetas['p'] )

    if (answer == 1):
        return likelihood_attribute_option
    else:
        return 1 - likelihood_attribute_option
```

These three components characterize a BACE application. Once the user specifies these for their problem, they can push these changes to the server and/or run simulations to see how the algorithm performs in a simulated survey experiment.

***

### Check Configuration

You can test whether your configuration file is correctly specified by using the file `check_configuration.py`. This file runs a few tests to make sure that key model components and functions are working as expected using your configuration file located in `BACE/user/configuration.py`. To check the configuration, run:

```sh
python check_configuration.py
```

### Save File and Push Changes

After making the changes above, your application will be set up to use BACE for your own survey experiment. Make sure to save `BACE/user/configuration.py` and push changes to Heroku so that the changes will be visible.

```sh
git add .
git commit -m "Update configuration.py for personal experiment."
git push heroku main
```

Once you have configured all of the model components above, you will be ready to test your application and try out some example API calls. Proceed to [[3c—Querying Your Application]].
