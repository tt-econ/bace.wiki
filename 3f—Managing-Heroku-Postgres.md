# Managing Heroku Postgres

This section provides some helpful information for working with Heroku Postgres that is specific to your application. In particular, it describes the process for:

* [Choosing the right tier](#choosing-a-postgres-tier)
* [Making changes to your database](#making-changes-to-your-database)

See Heroku's documentation for more helpful information on [Managing Heroku Postgres using the CLI](https://devcenter.heroku.com/articles/managing-heroku-postgres-using-cli).

## Choosing a Postgres Tier

This section provides information on how to select a Postgres tier for your application. For detailed information on the costs and features of different tiers, please see [Choosing the Right Heroku Postgres Plan](https://devcenter.heroku.com/articles/heroku-postgres-plans).

Most computation takes place directly on [Heroku dynos](https://devcenter.heroku.com/articles/dyno-types). Therefore, the primary purpose of the Postgres database is to store respondents' information between rounds. Researchers will typically scale the number of dynos in order to handle a high number of users at once, particularly when estimating many parameters (3+) at once. See [[3e—Deploying at Scale]] for more information on scaling dynos. The storage and RAM that are provided by the hobby Heroku Postgres tiers should be sufficient for most standard experiments. The `hobby-dev` plan can hold information for a total of 10,000 users while the `hobby-basic` plan can hold information for 10 million users. Note that tests to the API using the docs or load testing generate users as well.

The main bottleneck when choosing a Heroku Postgres tier for your application is the number of possible connections that can be made to the database. Both hobby Heroku Postgres tiers offer a maximum of 20 connections. As mentioned above, the user will typically scale the number of web workers or dynos connected to the application to handle more users at once. The user should not scale to more than 15-18 total web workers (\# dynos * \#workers per dyno) when using a hobby plan. Beyond this number, you may run out of Postgres connections. There are a few ways that a researcher that anticipates using more than 20 connections at a time can increase the number of available connections.

Standard tiers offer connection limits of 120 - 500 connections, which should be more than sufficient for most users. For example, the `heroku-postgresql:standard-0` tier offers 120 connection limits and plenty of storage. Tiers above the hobby level also offer a tool called PgBouncer that can be used to handle many database connections at once. PgBouncer can be enabled on the [server-side](https://devcenter.heroku.com/articles/postgres-connection-pooling) or [client-side](https://devcenter.heroku.com/articles/on-dyno-postgres-connection-pooling). We recommend enabling PgBouncer on the server-side. The application will default to using the URL for the connection pool if it is available. To [enable connection pooling](https://devcenter.heroku.com/articles/postgres-connection-pooling), simply use the following command:

```sh
heroku pg:connection-pooling:attach DATABASE_URL --as DATABASE_CONNECTION_POOL
```

The experienced user can use other connection pooling techniques to handle high numbers of connections, but using PgBouncer on a `heroku-postgresql:standard-0` tier should be sufficient for even high-traffic surveys. You can test how your application handles high levels of web traffic by following instructions for load testing in [[3e—Deploying at Scale]].

## Making Changes to your Database

You may want to make changes to your database for a variety of reasons. Perhaps, you want to delete existing test entries before deploying at scale. Alternatively, you may want to upgrade to a higher Heroku Postgres tier to increase speed, storage capacity, or the number of available connections when you move from developing your application to deploying a large-scale survey.

This section describes how you can make changes to your database. **Be careful not to delete sensitive data when following the steps below.** If you've already collected information from respondents that you need, make sure to save this information accordingly before deleting anything.

### Upgrading to a Higher Heroku Postgres Tier

If you want to migrate your database to a Heroku Postgres tier with higher limits for RAM, storage, and connections, follow the steps here: [Changing the Plan or Infrastructure of a Heroku Postgres Database](https://devcenter.heroku.com/articles/updating-heroku-postgres-databases). At the time of writing this, the only supported method for updates from a hobby tier requires [updating using pg:copy](https://devcenter.heroku.com/articles/updating-heroku-postgres-databases#updating-with-pg-copy).

### Deleting Entries

**Remember: only delete information that you do not need. Save any required information that you want to keep prior to making changes to your database.**

Use of the `heroku pg:psql` command requires that PostgreSQL is installed on your local computer. Follow [Heroku Postgres's instructions for working locally](https://devcenter.heroku.com/articles/heroku-postgresql#local-setup) to make sure that PostgreSQL is installed on your computer. Instructions differ based on your operating system. To perform the operations in this section, you must first **make sure that `heroku pg:psql` works on your local system by following the instructions provided in the link above**.

You can delete entries from the profiles table to make space for new users. This can be done from an interactive Postgres terminal. Enter the terminal using:

```sh
heroku pg:psql
```
Delete entries using:
```sql
DELETE FROM profiles WHERE condition;
```

For example, you can delete all entries with `survey_id` variables that contain `"test"`. This can be done using the following query.

```sql
DELETE FROM profiles
WHERE profiles.survey_id LIKE '%test%';
```

### Delete Entire Profiles Table

If you want to delete the existing `profiles` table in your database entirely, you can do this using the file `BACE/database/setup_database.py`. Make sure to save any information that you want to keep. To delete the existing `profiles` table, change line 13 in `BACE/database/setup_database.py` to `True`. Save the file after making the change.

```python
delete_profiles_table = True
```
Then, run the file. From the home directory:
```sh
python BACE/database/setup_database.py
```
Follow the instructions to confirm that you want to delete the existing table, and all data will be deleted. A new, empty `profiles` table will be created in its space. This can be used to clear space in your database or delete trial entries prior to running a full-scale experiment.

### Deleting the Entire Database

If you have not collected responses yet, do not have any sensitive data in your database, or are finished collecting data and want to destroy your database, you can delete your database entirely. Delete the database using the commands below. You will need to confirm this request as the database cannot be recovered.

```console
$ heroku addons:destroy heroku-postgresql:<PLAN_NAME>
```

If you forgot the plan name that you are using, you can find this out by running `heroku addons`.

After deleting the database, you can provision a new database by following the steps in [[3a—Clone and Deploy Application]] For more information on choosing the right tier, see section [[3f—Managing Heroku Postgres]] or Heroku's guide for [Choosing the Right Heroku Postgres Plan](https://devcenter.heroku.com/articles/heroku-postgres-plans).

### Conclusion

This wiki page is useful if you need to make changes to your database. It describes how to choose a Postgres tier, change to a different tier, and make changes to an existing database. [[4—Qualtrics Integration and Custom Queries]] describes how to set up a Qualtrics survey to work with your application.
