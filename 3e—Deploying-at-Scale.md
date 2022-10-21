# Deploying at Scale

This section provides helpful information for deploying your survey at scale. Up to this point, your application has only experienced a few requests at a time. When you deploy your survey, the application will need to handle multiple requests at once. Depending on the complexity of your configuration and the expected number of users, you may need to adjust computational resources to handle increased traffic at scale. In this section, we walk through the process of load testing your application to see how response times scale with the number of respondents and discuss how you can scale resources to accommodate more users.

Tuning Parameters:
* `BACE/user/configuration.py`
    * `nsamples`
        * This parameter governs the number of points that are sampled from `theta_parameters` to form your prior distribution. As you increase `nsamples`, the number of points used to estimate the posterior increases, and estimates will become more precise. However, increasing `nsamples` also increases the computation time required to update beliefs and choose new designs. Thus, users must trade off precision and speed. 
        * A sensible default for this variable is 5000 - 10000 points.
    * Bayesian Optimization Parameters - To choose the optimal next design, the Bayesian Optimization algorithm selects `n_starting_points` at random and computes the mutual information at these initial points. This corresponds to the model's data. For `n_iterations` subsequent iterations, a Gaussian process is fit to the data, the design that offers the highest expected improvement is chosen, and the mutual information is computed at that design. This observation is added to the model's data, and the fitting process is repeated. Increasing both `n_initial_points` and `n_iterations` will weakly improve optimization performance at the expense of computation time. A sensible default for `n_initial_points` is 10. A sensible default for `n_iterations` is 15.
`max_time` is the maximum time to spend on the Bayesian Optimization step. If the optimization step takes longer than `max_time`, the process is ended and the design with the highest expected improvement


## Load Testing

We wrote a script to help you test how your application will run at scale. We use [Locust](https://locust.io/), an open source load testing tool, to see how your program will handle multiple users at once. Follow the instructions to [install Locust on your local computer](https://docs.locust.io/en/stable/installation.html) prior to working through this section.

The key file that will be used is `load_testing.py`, which is located in the root of your directory. This file is currently set up to work with only the standard router calls. Unless you have added many features to `BACE/user/router_qualtrics_custom.py` that take significant amounts of time, it should be sufficient to load test using the standard router.

The file defines the `AppUser` class. On startup, the file creates a new `AppUser`, which creates a profile at `https://[your-app].herokuapp.com/standard/create_profile`. It stores the new user's `profile_id`, and chooses the first design by making a PUT request to `https://[your-app].herokuapp.com/standard/first_design`. The program then performs repeated calls to the `https://[your-app].herokuapp.com/standard/update_and_choose`, waiting 2 to 4 seconds between each call for each `AppUser`. The basic script can be updated to handle additional calls/requests depending on how you have coded your application.

Make sure to set up locust for your environment by following the link above. Start a new load testing session, by running:

```sh
locust -f load_testing.py
[2022-06-07 12:59:35,463] DESKTOP-VBEES43/INFO/locust.main: Starting web interface at http://0.0.0.0:8089 (accepting connections from all network interfaces)
[2022-06-07 12:59:35,499] DESKTOP-VBEES43/INFO/locust.main: Starting Locust 2.9.0
```

The command will tell you how to access the locally hosted web interface, which is typically available at `http://0.0.0.0:8089` or `localhost:8089`, in your browser. Specify the number of users, the spawn rate, and the host website for your application (`https://[your-app].herokuapp.com`). *Do not include a trailing forward slash, /, when typing the web address.* Click `Start swarming` and a new test will begin. The web page records the response times for each type of request. You can scale to multiple users by clicking `Edit` and changing the `Number of users` and `Spawn rate`.

To exit the locust test in the command line, hit `Ctrl + c` or click `Stop` in your web browser. Aggregate timing statistics will be printed.

You can then scale the number of dynos and/or the number of workers by following the instructions in [Managing Dynos](#managing-dynos) and perform new tests. The number of concurrent users that your application should be able to handle will depend on how you choose to deploy the survey. If you can handle 10-15 concurrent users at reasonable speeds, then you should be fine. Care should be taken to make sure that your application scales reasonably for multiple users; otherwise, the application may slow down or time out.

## Managing Dynos

See Heroku's page on [Optimizing Dyno Usage](https://devcenter.heroku.com/articles/optimizing-dyno-usage) for detailed information on how to choose the number of dynos and workers running for your application.

Computation in your BACE application is performed primarily by [dynos](https://www.heroku.com/dynos). While the Heroku Postgres database stores profile information in between questions, the computation required to update posterior beliefs and choose future designs takes place on Heroku Dynos. A single Free dyno is helpful for development and initial testing. However, depending on the number of parameters you wish to estimate and the number of users that will concurrently take the survey, you may need to increase the type and number of dynos that are running to handle increased web traffic. If you are estimating 2+ parameters and/or expect very high traffic, then you will likely need to change the number of dynos that you use.

Pricing information for different dyno types can be found [here](https://www.heroku.com/dynos), and detailed information on how to set and scale dynos can be found [here](https://devcenter.heroku.com/articles/dyno-types). For most surveys, a few dynos at hobby or standard tiers should sufficiently handle web traffic.

**Note, you pay for the time that dynos are deployed, so make sure to scale down the number of dynos after your survey is finished.**

You can monitor the response time, throughput, and memory usage for your application from the dashboard of your application (dashboard.heroku.com/apps/[your-app]). 

### Scaling the Number and Type of Dynos

The number and type of dynos can be managed from the Resources tab on your Heroku dashboard. These can also be changed directly from the Heroku CLI.

For example, to change to a `standard-1x` dyno, run:

```sh
heroku ps:type web=standard-1x
```

To implement 4 dynos running concurrently, use the command:

```sh
heroku ps:scale web=4
```

For information on your current dyno usage, type:

```sh
heroku ps
```

This will tell you the number and status of dynos that you currently have running. As mentioned above, when you are not actively using your application or a survey is not deployed, you can scale down the type and number of dynos to save money. For example, to scale back down to one hobby worker while making changes to an application that is not currently part of a survey experiment, run:

```sh
heroku ps:scale web=1
heroku ps:type hobby
```

### Scaling the Number of Workers

You can scale the number of workers running concurrently on a dyno by editing the `Procfile` in the home directory of your application. This allows multiple web workers to run on the same dyno. The number of `uvicorn` workers can be set with the `-w` flag. For example, to scale to run 3 workers per dyno, edit the `Procfile` to read:

```sh
web: gunicorn -w 3 -k uvicorn.workers.UvicornWorker main:app
```

Save the file and push changes to Heroku, and your application will now run with three workers per dyno.

For recommendations on the number of Gunicorn workers to run based on your selected Dyno Type, see [Optimizing Dyno Usage: Python](https://devcenter.heroku.com/articles/optimizing-dyno-usage#python).


### Warning: Monitor Database Connections

Be careful when scaling the number of workers and dynos if you are using a hobby tier for Heroku Postgres. At the time of writing this, Heroku Postgres hobby tiers have a maximum connection limit of 20 connections. Each worker creates a connection, so the number of workers times the number of dynos needs to be less than the connection limit for your chosen Heroku Postgres tier, unless you are using a connection pooler like PgBouncer. See [[3f—Managing Postgres]] for more information on choosing the right Postgres tier if you plan to scale up the number of workers and dynos beyond the connection limits for your chosen tier.




