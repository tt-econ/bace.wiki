# Clone and Deploy Application

In this section, we describe how to clone the BACE repository, create a [FastAPI](https://fastapi.tiangolo.com/) application, and deploy the application on Heroku. This tutorial uses Heroku because it offers a free tier that is useful for development and allows users to attach and manage a database easily. However, experienced individuals can host the application using their preferred web service (e.g. AWS, Azure, Digital Ocean, etc.).

## Required Setup Tools

Before we begin, you will need to [create a free Heroku account](https://signup.heroku.com/) and install a few required tools.
* [Install Git on your device](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* [Set up Heroku CLI on your device](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)
* [Download and install Python on your device](https://www.python.org/downloads/)

After installing these programs, you will be ready to clone and host your own BACE application.

## Clone BACE Repository

The home page for this project can be found at [https://github.com/mhdrake/bace](https://github.com/mhdrake/bace). Start by creating the folder on your local computer where you want to store the project, and navigate to that folder from the command line. For example:

for Linux:
```sh
cd /home/user/my_project
```
for macOS:
```sh
cd /Users/user/my_project
```
for Windows:
```sh
cd C:/Users/user/my_project
```

You can clone a repository from the command line using `git clone <url>`.

```sh
git clone https://github.com/mhdrake/bace.git
```

This creates a copy of our repository on your local computer. If you have any trouble, see the [GitHub docs for creating and managing repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/). If you use Visual Studio Code, then you can follow alternative instructions for [working with GitHub in VS Code](https://code.visualstudio.com/docs/editor/github).

Next, navigate to the repository that you just created.

```sh
cd bace
```

## Install Python Requirements

In this section, you will install the required Python packages on your local computer. We recommend creating a virtual environment prior to installing `requirements.txt`. A virtual environment is not required but is useful for managing different versions of Python packages. Follow the instructions for [installing and using pip and virtual environments](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/) to do so.

Next, install the required Python packages. This step may take a few minutes.

```sh
python -m pip install -r requirements.txt
```

## Update Default Values

Go to the file `./BACE/user/configuration.py`. This file specifies default values for how you want your application to run. For now, update `author_name` with your name. Make sure to save the file after you have made any changes to this document. Note, the other variables in this file specify default values for how the algorithm should run and can be changed later. We recommend first deploying the initial application prior to changing these values to make sure that your application is functioning correctly with Heroku.

```python
#Input your name here
author_name = 'Your Name Here'
```

## Create an Application on Heroku

In this section, we will deploy your application to a remote Heroku server using Git. For detailed instructions or answers to additional questions, see [Deploying with Git](https://devcenter.heroku.com/articles/git) on Heroku's website.

First, create an app using the `heroku create` CLI command.

```sh
heroku create
```

This creates a new, empty application on Heroku. You can find the Web URL and other application-specific information by running `heroku apps:info`. This is the URL that you will use to access your API. Next, add changes you have made to your application and push these changes so that they are hosted on Heroku.

```sh
git add .
git commit -m "Deploy BACE"
git push heroku main
```

When this runs successfully, your application code will be pushed to a remote repository hosted on Heroku, and your application will be running. This may take a couple of minutes. After the push completes, you can confirm that your application is running by opening up a web browser and pasting your application's URL, `https://<your-app>.herokuapp.com/`, into the address bar. Recall, your application information is available from the command `heroku apps:info` or can be found online now on your Heroku dashboard. 

In your browser window at your app's URL, you should see:

> <b>Bayesian Adaptive Choice Experiment (BACE)</b>
> <br>
> Author: \<your-name\>
> <br>
> Your application is up and running. For more information, check out our <a href="https://github.com/mhdrake/bace_backend">GitHub repository</a>.

If you see this message with your name, great news! Your application is now up and running and you can start updating the code to meet your specific needs. 

## Making Changes to your Application

Changes to code within your local repository will **not be implemented on your application until you push these changes to Heroku**. You can do this from the command line using Git. After you've made changes and saved them, push the changes using:

```sh
git add .
git commit -m "Description of changes"
git push heroku main
```

## Provision Database Using Heroku Postgres

In this section, we describe how to configure a database for your personal experiment and deploy your database on Heroku Postgres. For further details, see the [Heroku Postgres guide](https://devcenter.heroku.com/articles/heroku-postgresql#provisioning-heroku-postgres) online. Note, there is no requirement to host your database using Heroku Postgres; you can use any hosting service that you feel comfortable with.

### Provision New Database

The command `heroku addons` will display possible add-ons provisioned to your existing Heroku application. To create a new database that is attached to your application, use the following command:

```sh
$ heroku addons:create heroku-postgresql:<PLAN_NAME>
```

The list of available Heroku Postgres plans can be found on Heroku's website [here](https://elements.heroku.com/addons/heroku-postgresql). This webpage lists the features and pricing for different tiers and includes the command line code for generating each type.

While developing your application, we recommend using the `hobby-dev` tier. This tier is free and will allow you to become familiar with the BACE framework. Once you are ready to deploy your survey, you can upgrade to a higher database tier to make sure that your application has the required RAM, memory, and number of connections necessary to function at scale. Simple experiments with 1-2 variables should operate fine with the hobby tier. As you increase the number of variables, more connections may be required. See the section, [Choosing a Postgres Tier](#choosing-a-postgres-tier) for more details.

To create a hobby tier database, run the following code from the command line.

```
$ heroku addons:create heroku-postgresql:hobby-dev
```

It may take a moment to prepare your database, particularly if you use higher Postgres tiers. You can monitor the status of the database using the `heroku pg:wait` command. 

```console
$ heroku pg:wait
```

The status will transition from '...preparing' to '...available' when the database is provisioned. When your database is available, you can proceed to set up the remaining parts of your database. 

Confirm that a database is deployed and connected to your application before proceeding. After provisioning your database, you can make sure that this database is attached to your application by rerunning the command `heroku addons`. A new `heroku-postgresql` will be visible along with the chosen plan, monthly pricing, and current state of the database.

```sh
$ heroku addons
Add-on                                          Plan         Price      State  
──────────────────────────────────────────────  ───────────  ─────────  ───────
heroku-postgresql (postgresql-regular-48521)    hobby-dev    free       created
 └─ as DATABASE
```

### Prepare Database

Next, you will create the tables in your Postgres database that are required for your application. We prepared a script that will create the required tables in your Heroku Postgres database. From the command line, run:

```sh
$ source prepare_database.sh

$DATABASE_URL is set.
$DATABASE_CONNECTION_POOL_URL is empty.
Attempting connection.
Connection successful.
Successfully created new profiles table.
```

You will see confirmation that the $DATABASE_URL is set, your local computer was able to connect to Postgres, and the profiles table was successfully created. You can check that the table was created by going to your Heroku dashboard online and checking the Heroku Postgres add-on. Your database should contain 1 table if the script ran correctly.

Note, You can connect to this database from your local computer using the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli). For example, you can use `heroku pg:info` to check the status of your database or use `heroku pg:wait` to monitor the status of your database and see when it becomes available. For more details on making changes/altering your database from the command line, see [Managing Heroku Postgres using the CLI](https://devcenter.heroku.com/articles/managing-heroku-postgres-using-cli). Please be aware that some additional features of the Heroku CLI require that PostgreSQL is installed on your local computer.

### Conclusion

In this section, you cloned the BACE repository to your local computer and started hosting a BACE application on Heroku. You also provisioned a Heroku Postgres database and set up the required tables that will be used by the application. In the next section, you will configure your experiment to run for your desired model. Proceed to [[3b—Configure BACE]].
