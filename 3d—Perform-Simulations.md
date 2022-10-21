# Simulation

In this section, we describe how to run a simulated experiment with the parameters you have defined in `BACE/user/configuration.py`. The relevant files are `simulation.py` and `simulation_output/figures.R`. Important: the simulation file relies on the specifications set in `BACE/user/configuration.py`. Make sure to set up this file prior to running a simulation.

## Perform Simulation

To perform a simulation with your specified parameters, run the file `simulation.py`. From your home directory, run:

```sh
python simulation.py
```

This file runs a simulated experiment 100 different "users" answering 40 rounds of questions chosen using different methods. For each "user", a "true" parameter is drawn from the prior distribution specified in `theta_parameters`. The algorithm simulates asking 40 rounds of questions to each individual and computes the posterior mean for each parameter after each round. We compare performance for questions that are chosen randomly vs. questions that are chosen to maximize the mutual information criterion. To change the number of simulations per round, the total number of rounds, and other specifications, you can update the `simulation_parameters` object in `simulation.py`. The simulation is useful for estimating computation time and precision for different levels of `nsamples` and other tuning parameters. The simulation produces a .csv file, `simulation_output/simulation.csv`.

## Produce Figures

After running a simulation, you can produce graphs to understand how your model performs compared to randomly selected designs using the same posterior updating scheme. To produce basic figures, change the directory to the simulation folder and run the file `figures.R`.

```sh
cd simulation_output
Rscript figures.R
```

This file will produce:

* Scatterplots comparing the true parameter and estimated parameter across rounds.
* Figures displaying the average mean squared error by method across rounds.
* A histogram comparing the average time for each round by method.

These figures are useful for understanding the performance and timing you can expect given your experiment configuration and can be found in the `simulation_output/` folder.

Note: After running `Rscript figures.R`, make sure to change your working directory in the command line back to the base by running `cd ..`.

### Example Figures

The figure below is an example figure produced from a simulation using the configuration file defined in `BACE/example_files/example_configuration.py`. That file describes the example found in [[2—Discrete Choice Example]]. Below, we plot the average mean squared error in WTP estimates for how much simulated individuals value the type of pen using questions that are chosen using BACE (Red) or randomly chosen designs (Blue). We also provide a scatterplot of the true parameter value vs. the estimated parameter value using both methods.

![figure_pen_type](https://user-images.githubusercontent.com/42039641/190212270-85815212-b31a-47b8-94e8-e957168491db.png)

![scatter_pen_type](https://user-images.githubusercontent.com/42039641/190212292-2e494cba-e794-4dcd-b3ac-2313301a4933.png)

## Conclusion

Running a simulation is a useful process for a few reasons. First, you can understand how optimally chosen questions perform compared to randomly chosen questions. Second, running a simulation should help you identify if there are major errors in the configuration file that you defined. Finally, it gives you a rough idea of how long each question will take given your current configuration file. You can tune `nsamples`, `n_initial_points`, and `n_iterations` in your `BACE/user/configuration.py` file to compare performance and timing across different specifications.

The next two sections are useful to review prior to deploying your survey at scale:

* [[3e—Deploying at Scale]] - This section describes how to run a load test on your web application. The process for selecting optimal questions is computationally intensive. As more users start taking your survey, this can strain your Heroku application. This section describes how to test your system at different numbers of users and explains how to scale web resources effectively prior to running a large-scale experiment.
* [[3f—Managing Heroku Postgres]] - Most people will be fine using the basic, free Heroku Postgres tier. However, users that want to make changes to their database or upgrade to a higher Postgres tier can review this section.