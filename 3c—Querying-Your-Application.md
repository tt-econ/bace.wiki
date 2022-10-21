# Testing and Querying Your Application

This section describes how to perform the key API requests that are required to run a survey experiment using BACE. FastAPI applications make it easy to perform these tests from your application through Swagger UI. Start by navigating to `https://your-app.herokuapp.com/docs`. This will take you to the API documentation for your application. Make sure to set up your application beforehand and push any changes to Heroku that you want to be available during testing. This page will show you possible API calls that can be made to your application.

For the purposes of this section, we will focus on the `standard` route. The `qualtrics` route is discussed in [[4—Qualtrics Integration and Custom Queries]]. Example output is generated using the configuration in `BACE/example_files/configuration.py` described in [[2—Discrete Choice Example]]. To follow along, copy and paste the contents of this file into `BACE/user/configuration.py` and push changes to Heroku.

> **Note** 
> If you run into problems while testing your application, you can use the command `heroku logs --tail` to view the logs and troubleshoot errors.

There are five basic calls that can be made to your application. The type of request is given in parentheses, and the URL that is used to make the request is provided.
* (POST) `https://your-app.herokuapp.com/standard/create_profile`
    * This call is used to create and store a profile for a new survey respondent.
* (PUT) `https://your-app.herokuapp.com/standard/first_design`
    * This call is used to compute and return the first optimal design for a user.
* (PUT) `https://your-app.herokuapp.com/standard/update_and_choose`
    * This call updates the posterior distribution over possible preference parameters based on a user's answer. It then computes and returns the next optimal design that will be shown to a user.
* (PUT) `https://your-app.herokuapp.com/standard/update_and_return_estimates`
    * This call updates the posterior distribution over possible preference parameters based on a user's answer. It then computes and returns the mean posterior estimates for the individual. This call should be made when an individual will be asked no more questions. 
* (GET) `https://your-app.herokuapp.com/standard/random_design`
    * This call retrieves a random design that can be shown to a respondent.

### Random Design

First, we will test that the `designs` table was created correctly. We can make a GET request to your API to obtain a random design. To do this, click the dropdown menu on`/standard/random_design`. Then click `Try it out` and `Execute`.

![image](https://user-images.githubusercontent.com/42039641/190204775-d8afb436-d39a-4d94-9a36-6cf54663be01.png)

If the call is made successfully, you should see a successful response code and a Response Body containing a randomly chosen design that could be shown to a respondent. The random design that was chosen for this case has the following characteristics:

```json
{
  "design": [ 5, 1, 0]
}
```

The API successfully retrieved a random design from the application. Depending on your preferred survey platform, you can provide custom coding to display this information to your respondents in a user-friendly manner.

Example codes for making and storing the GET request are shown in Python below:

Python Implementation Using Requests:
```python
import requests
import json

url = "https://mysterious-woodland-15617.herokuapp.com/standard/random_design"

payload = json.dumps({
  "survey_id": "test"
})
headers = {
  'Content-Type': 'application/json'
}

response = requests.request("GET", url, headers=headers, data=payload)

print(response.text)
```

Now that you understand how to test out application calls and have confirmed that your application is running, we can work through the key calls that are used to perform an experiment.

### Step 1: Create Profile

You need to create an entry in the `profiles` table for each respondent. This table stores the respondent's preference parameters, design history, answer history, and other profile-specific information. You will make a POST request to `https://your-app.herokuapp.com/standard/create_profile`. Include the parameter `survey_id` when making this request. You will receive back the user's `profile_id`, which can be stored and used for accessing the unique profile.

To test creating a profile, open the `/standard/create_profile` dropdown menu. Click `Try it out`. Change the request body to a test string, such as `"test_survey_id"`. Then click `Execute`. You should receive back a unique integer `profile_id` that can be stored to access the user's profile.

![image](https://user-images.githubusercontent.com/42039641/180556874-155a40a4-8915-42d5-8eb5-2923e82694b0.png)

The unique `profile_id` for the individual with `survey_id = "test_survey_id"` in this request is `2`. You would store this `profile_id` for the user, and use it to make future queries.

The code for implementing the same request in Python is given below:

Python implementation using Requests
```python
import requests
import json

url = "https://mysterious-woodland-15617.herokuapp.com/standard/create_profile"

payload = json.dumps({
  "survey_id": "test_survey_id"
})
headers = {
  'Content-Type': 'application/json'
}

response = requests.request("POST", url, headers=headers, data=payload)

print(response.text)
```

### Step 2: Retrieve First Design

Now that you have created a profile in your database for the user and stored the user's `profile_id`, you can compute the first design that will be shown to the respondent. This is done by making a PUT request to `https://your-app.herokuapp.com/standard/first_design`. Make this request using the `/standard/first_design` dropdown menu. Include in the body of the request your user's `profile_id`. You will then receive back the design that will be shown to the user.

* Note, when testing this request make sure to update the request body to use the `profile_id` that was just created.

![image](https://user-images.githubusercontent.com/42039641/190205211-229c585a-05ee-4717-b976-826ce310240a.png)

For the query above, the first design that was chosen has the following characteristics.

```json
{
  "design": [
    0,
    -1,
    0
  ]
}
```

You can then use custom coding in your preferred survey framework to store the `design` and translate the `design` above into a user-friendly format that can be shown to a respondent.

Example code for implementing this request in Python is provided below.

```python

import requests
import json

url = "https://mysterious-woodland-15617.herokuapp.com/standard/first_design"

payload = json.dumps({
  "profile_id": 2
})
headers = {
  'Content-Type': 'application/json'
}

response = requests.request("PUT", url, headers=headers, data=payload)

print(response.text)
```

### Step 3: Update and Choose

After displaying the first design to the user, you will record the individual's choice in your survey application. You can then send this information back to the API. The application will update the posterior distribution and select the next optimal design. To do this, make a PUT request to `https://your-app.herokuapp.com/standard/update_and_choose`. Include in the response body the user's `profile_id` and `answer` to the previous question. You will receive a response with the next optimal design.

This call will be used repeatedly until the final question has been shown to a respondent. After each survey question, record the user's answer and make the same PUT call to receive a new question. Test this call using the `/standard/update_and_choose` dropdown menu. Remember to update `profile_id` and `answer` in the Request body.

![image](https://user-images.githubusercontent.com/42039641/190205624-4a4de396-6172-499b-bb4d-f42194a3123e.png)

Example Python code to make this request is provided below.

```python
import requests
import json

url = "https://mysterious-woodland-15617.herokuapp.com/standard/update_and_choose"

payload = json.dumps({
  "profile_id": 21,
  "answer": 1
})
headers = {
  'Content-Type': 'application/json'
}

response = requests.request("PUT", url, headers=headers, data=payload)

print(response.text)

```

### Step 4: Update and Return Estimates

Finally, after the final question is shown to an individual and their answer is recorded, you can obtain the initial posterior estimates for the user. Note: alternative methods can be used after the experiment to estimate the preference parameters based on the user's data. This call returns the mean posterior estimates after the sequence of questions from the experiment.

Obtain posterior estimates by making a PUT call to `https://your-app.herokuapp.com/standard/update_and_return_estimates`. Include in the request body the individual's `profile_id` and `answer` to the previous design. You will receive back a response body that contains the mean posterior estimates for each parameter defined in `theta_parameters`. Test this call using the `/standard/update_and_return_estimates` dropdown menu.

![image](https://user-images.githubusercontent.com/42039641/190205800-6488832d-c19a-4466-8531-2f0a82df0712.png)

Python implementation for this query is provided below.

```python
import requests
import json

url = "https://mysterious-woodland-15617.herokuapp.com/standard/update_and_return_estimates"

payload = json.dumps({
  "profile_id": 21,
  "answer": 0
})
headers = {
  'Content-Type': 'application/json'
}

response = requests.request("PUT", url, headers=headers, data=payload)

print(response.text)

```

### Querying App Using Python

We provide a test script (`BACE/database/python_request_script.py`) that can be used to query your application using the Python `requests` library. This script performs each of the queries described above and prints the responses. You can run this file from the command line to make sure that all of the basic API calls described in this section are working for your application.

First, specify your application name in the `BACE/database/python_request_script.py` file. This corresponds to the `app_name` portion of the URL for your application, e.g. `https://{app_name}.herokuapp.com/`, and can be found using `heroku apps:info` from the command line. For example, if your application is hosted at the URL `https://boiling-ridge-03709.herokuapp.com/", then your application name would be `boiling-ridge-03709`.

```python
# Example for an application located at the URL "https://boiling-ridge-03709.herokuapp.com/"
app_name = "boiling-ridge-03709"
```

After updating `app_name`, you can run the file `BACE/database/python_request_script.py` to run test queries on each of the functions described above and print output to the terminal.

```sh
python BACE/database/python_request_script.py
```

### Troubleshooting Errors

If your application is not functioning correctly, you can view the logs for your Heroku application in order to identify what is causing the problems. To view logs from the command line, use the command `heroku logs --tail`. Alternatively, you can install free Heroku add-ons, such as [Papertrail](https://elements.heroku.com/addons/papertrail), to troubleshoot app errors from your web browser.

Oftentimes, errors may come from likelihood functions that do not properly handle inputs. For example, overflow errors may be triggered in logistic likelihood functions when calculating exponents for large utility differences. 

## Conclusion

This page shows you how to make the key API requests that are required to run a survey experiment using BACE. It shows how you can test them directly from FastAPI using Swagger UI. We performed test requests to obtain a random design, create a user's profile, obtain optimal designs, and return posterior estimates. The design responses will typically need to be converted into a user-friendly format that is compatible with your chosen platform. We provide example code for how to implement this in Qualtrics in [[4—Qualtrics Integration and Custom Queries]]. Custom coding can take place within your BACE application, or you can add custom code within your preferred survey platform.

Please proceed to section [[3d—Perform Simulations]] where you will learn how to run a simulated experiment with your configuration.
