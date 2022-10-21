# Qualtrics Integration and Custom Queries

The standard API calls are explained in [[3b—Configure BACE]] where we describe how to query your application. Please make sure that you review the material in that section before working through this example as knowledge of the function calls will be helpful for understanding this section. 

In this section, we describe how to map a chosen `design` into a more human-friendly format. We then provide an example for how to implement a survey in Qualtrics. This step is helpful if you are using an external survey website and feel more comfortable implementing custom code in Python directly in the application.

> **Warning**
> This section is set up to work with the configuration file found in `BACE/example_files/example_configuration.py`. To follow along, copy and paste the contents of that file into `BACE/user/configuration.py`. The custom coding used to interact with Qualtrics in this section is not guaranteed to work with a general configuration file. You should also paste the contents of the other `BACE/example_files/` into the relevant file found in `BACE/user`. **If users plan to use a custom router to handle queries, then they should anticipate making changes to `BACE/user/custom_models.py` and `BACE/user/router_qualtrics_custom.py`**. 

If you plan to make changes to your own custom router, we highly recommend working through the [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/query-params/). In particular, updates to `BACE/user/router_qualtrics_custom.py` should be informed by the FastAPI tutorial in the link above. For information on how to make changes to `BACE/user/custom_models.py`, see the page for specifying [Response Models on FastAPI](https://fastapi.tiangolo.com/tutorial/response-model/) or general information on the usage of [Pydantic Models](https://pydantic-docs.helpmanual.io/usage/models/).

## Mapping Design Details into Human Readable questions.

This section will involve making changes to three main files:

* BACE/user/design_details.py - Contains information specific to the user's choice problem.
* BACE/user/custom_models.py - Pydantic models that are helpful for formatting requests/responses in FastAPI.
* BACE/user/router_qualtrics_custom.py - Router for handling Qualtrics requests.

Start by specifying the `characteristics` for your choice problem in `BACE/user/design_details.py`. This section continues the example presented in [[2—Discrete Choice Example]]. In addition to price, we have two characteristics: ink color and pen type. These are specified as a dictionary object `characteristics`.

```python
characteristics = {
    'color': {
        "label": "Ink Color",
        "values": [
            "Blue",
            "Black"          
        ],
        "description": "Color of pen's ink."
    },
    'pen_type': {
        "label": "Pen Type",
        "values": [
            "Ballpoint",
            "Fountain"
        ],
        "description": "Style of pen"
    }
}
```

After specifying the `characteristics` object, define the function, `convert_design`, which takes as input the next optimal `design`, the `characteristics` object, the `question_no` of the current question, and the `base_price` of a pen. This function converts a `design` into three dictionary objects that store information that will be piped into Qualtrics. The function `convert_design`, along with helper functions used to format output, are included in the code block below. `convert_design` maps questions to text values from the `characteristics` object. We have set up the function to map questions into a discrete choice framework with two options where each option is described by price, color, and pen_type. `map_designs` translates numerical designs into the `base` and `treat` values for each characteristic. `choice_message` formats an answer choice that is helpful for storing Qualtrics embedded data in a table. These functions will generally differ for each user.

```python


def convert_design(design, characteristics, question_no=0, base_price=base_price):
    """
    Helper function to convert question information into Qualtrics readable format.
    Inputs:
        design: Next optimal design
        characteristics (dict): Dictionary with all possible characteristics.
        question_no (int): Question number for labeling output variables. (Useful for Qualtrics embedded data)
        base_price: Price for base pen.
    Output:
        base (dict): Dictionary object with characteristics for the base option
        treat (dict): Dictionary object with characteristics for the treated option
        design (dict): Dictionary object with design characteristics.
    """

    base = {}
    treat = {}

    # Set price values
    base["price_"+str(question_no)] = np.round(float(base_price), 2)
    treat["price_"+str(question_no)] = np.round(float(base_price + design[0]), 2)

    # Set color values
    base_color, treat_color = map_designs(design[1])
    base["color_" + str(question_no)] = characteristics["color"]["values"][base_color]
    treat["color_" + str(question_no)] = characteristics["color"]["values"][treat_color]

    # Set type values
    base_type, treat_type = map_designs(design[2])
    base["type_" + str(question_no)] = characteristics["pen_type"]["values"][base_type]
    treat["type_" + str(question_no)] = characteristics["pen_type"]["values"][treat_type]

    # Rename columns in design
    new_design = {}
    new_design["q_" + str(question_no)] = design.tolist()

    # Add question message:
    base["choice_message_" + str(question_no)] = choice_message("base", "Option A", question_no)
    treat["choice_message_" + str(question_no)] = choice_message("treat", "Option B", question_no)

    return base, treat, new_design

def map_designs(difference):

    if difference == 1:
        return 0, 1
    elif difference == -1:
        return 1, 0
    else:
        level = int(np.random.uniform() < 0.5)
        return level, level

def choice_message(option, option_title, question_no=0):

    answer_choice = (
        f'<table border="1" cellpadding="1" cellspacing="1" style="width:320px;">'
        f'<tbody><tr><td style="text-align: center;">'
        f'{option_title}'
        '</td></tr><tr><td style="text-align: center;">'
        '<strong>Price</strong><br>'
        '$${e://Field/'
        f'response.{option}.price_{question_no}'
        '}</td></tr><tr><td style="text-align: center;">'
        '<strong>Ink Color</strong><br>'
        '${e://Field/'
        f'response.{option}.color_{question_no}'
        '}</td></tr><tr><td style="text-align: center;">'
        '<strong>Pen Type</strong><br>'
        '${e://Field/'
        f'response.{option}.type_{question_no}'
        '}</td></tr></tbody></table>'
    )
```

The file `BACE/user/router_qualtrics_custom.py` is set up as an additional router that can handle requests that are specific to Qualtrics. For more information on how to declare paths and handle requests, see the [FastAPI User Guide](https://fastapi.tiangolo.com/tutorial/query-params/). The file `BACE/user/custom_models.py` is used to define Pydantic models that help validate the information that is sent to and from your application. For more information on how to define custom models, see [the FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/body/) and the [pydantic documentation](https://pydantic-docs.helpmanual.io/). **As mentioned above, users defining a custom router will likely need to make changes to both `BACE/user/custom_models.py` and `BACE/user/router_qualtrics_custom.py` in order to handle changes to `BACE/user/design_details.py`.**

### Example mapping

Given a `design`, the code will assign text values to two different options that the user can choose from. Consider the following `design`:

```python
design: [1.2, 1, -1]
```

The question information is mapped into a format that will be stored and used by the survey website.

![image](https://user-images.githubusercontent.com/42039641/180582602-de6b047a-b17e-45f0-b12b-cbd65128e057.png)


### Setting up a Qualtrics Survey

In this section, we describe how to set up a survey that chooses optimal questions using your new API. While we set up a survey with Qualtrics in this walkthrough, the general principles apply to any survey framework that supports API calls. Please make sure you have read [[3c—Querying Your Application]] prior to working through this example. We will update the application to transfer additional information back and forth between Qualtrics. This section assumes some familiarity in working with Qualtrics. You should be able to create survey questions and understand how to work with the survey flow. Links for some basic survey features can be found here:

* [Survey Flow Overview](https://www.qualtrics.com/support/survey-platform/survey-module/survey-flow/survey-flow-overview/)
* [Embedded Data](https://www.qualtrics.com/support/survey-platform/survey-module/survey-flow/standard-elements/embedded-data/)
* [Web Service](https://www.qualtrics.com/support/survey-platform/survey-module/survey-flow/advanced-elements/web-service/)
* Basics
    * [Creating Questions](https://www.qualtrics.com/support/survey-platform/survey-module/editing-questions/creating-questions/?parent=p0030)
    * [Piped Text](https://www.qualtrics.com/support/survey-platform/survey-module/editing-questions/piped-text/piped-text-overview/?parent=p0064)
    * [Formatting Question](https://www.qualtrics.com/support/survey-platform/survey-module/editing-questions/formatting-questions/?parent=p0030)

The QSF file for the example survey described below is contained in `BACE/survey_example/Pen_Example.qsf`. To follow along, you can create a new survey in Qualtrics by importing this QSF file into Qualtrics. [Instructions for importing surveys](https://www.qualtrics.com/support/survey-platform/survey-module/survey-tools/import-and-export-surveys/) are available on the Qualtrics website.

#### Collect User Information and Create Profile

First, use survey questions to collect information about your user that will be used to create the user's profile. In particular, we need to collect a `survey_id` from the user with a survey question. We then store this information as embedded data. More detailed instructions for this process are described on the Qualtrics site: [Embedded Data](https://www.qualtrics.com/support/survey-platform/survey-module/survey-flow/standard-elements/embedded-data/).

Start by adding a question that asks for the user's user id.

![image](https://user-images.githubusercontent.com/42039641/172398440-ca58ecd5-94a9-424d-9bb7-40d02ed06fb8.png)

Open up the survey flow element. Underneath the Survey ID block, click 'Add Below' -> 'Embedded Data'. We can then access and store the answer to this question as the embedded data variable `${e://Field/survey_id}`. To access question information, click the dropdown menu when adding embedded data -> 'Insert Piped Text' -> 'Survey Question' -> 'survey_id' -> 'What is your survey id?`.

Note, understanding how to access data from previous questions is important as we will need this in order to send info from the survey tool to your application and pipe responses into the survey. Make sure to review Qualtric's guide for [setting embedded data](https://www.qualtrics.com/support/survey-platform/survey-module/survey-flow/standard-elements/embedded-data/) if you have any questions.

![image](https://user-images.githubusercontent.com/42039641/190217649-3ab1f1ef-52fc-469d-a730-37839c897e58.png)

For ease later, you can set an embedded data block to store `response.profile_id` and `profile_id`. After you set up embedded data to be saved, the first web service element will look like:

![image](https://user-images.githubusercontent.com/42039641/190217939-ec226fe5-f4e0-4cf9-8408-4328aac010b2.png)

### Create Profile Using Web Service

In this section, we will create a profile for the user by connecting to our application using a web service. Note: you can use custom JavaScript within Qualtrics to handle web requests; however, the Web Service feature is recommended for people less familiar with APIs. We recommend reviewing information on the [Qualtrics web service feature](https://www.qualtrics.com/support/survey-platform/survey-module/survey-flow/advanced-elements/web-service/) if questions arise while implementing the remaining sections.

Return to the survey flow. Add a Web Service element below the embedded data block that you just used to set the `survey_id` variable. The Web Service feature allows us to send and receive information from a specific URL. To create the user's profile, we will send a POST request to your application. Add the `survey_id` as a body parameter of your POST request using the 'application/json' type. When triggered, this web service element will make a call to the URL `https://[your-app].herokuapp.com/qualtrics_custom/create_profile`.

Qualtrics allows you to test API calls using the 'test' button. This sends your request to the specified URL and receives feedback that can be stored as embedded data. Note that embedded data variables will not be stored by Qualtrics until users have input their data. For example, once a respondent answers the survey_id question, then ${e://Field/survey_id} will be replaced by the user's answer. If a test fails (particularly when debugging user-defined functions), click 'View Raw Data' to see what is being returned by your call. It is possible that the application requires input of a certain type that is not included in the body of your request because embedded data is not populated while testing Web Service elements. 

We've added a feature that makes saving embedded data easier using this test button. 

> **Note**
> The test feature described here is implemented using custom code and Pydantic models defined in `BACE/user/router_qualtrics_custom.py` and `BACE/user/custom_models.py`. You may need to change these files to reflect changes to `BACE/user/design_details.py` if you want to incorporate a similar test feature on your custom router.

To use the test feature, add the parameter `test` equal to the string `'test'` as a body parameter to your request. This returns sample feedback that you can use to set up your Web Service to store embedded data. After sending a test request, you will receive a response indicating that a profile has been created for this survey id with a specific `profile_id`. (Note, if the 'test' parameter is set, then the profile_id will equal 0). Note this 'test' feature requires custom coding and is only implemented for the functions described below.

After running a test API call, we will need to store these variables as embedded data. Select 'All' and click 'Add Embedded Data'. When a user arrives to this portion of the survey, the web service element will be triggered creating a new profile for that user. We store the user's `profile_id` and other profile-specific variables as embedded data.

![image](https://user-images.githubusercontent.com/42039641/172403254-35a28ff2-8afc-4eab-a504-1a2dc4423f6e.png)

<font size="+1">**Warning: Make sure to remove the test parameter after setting embedded data and before deploying. If the test parameter is set to "test", then you will not be running queries on your database**</font>

We can now review what's going on in the Web Service Element that you just created.

* We are going to make a POST call to `https://[your-app].herokuapp.com/qualtrics_custom/create_profile`.
* The `survey_id` for the user will be included as a body parameter in this request.
* In the background, the web application queries the database that you just created and creates a profile specific to the user.
* Qualtrics receives back the user's `profile_id` and other information that is specific to the application. Additional information is defined in `BACE/user/design_details.py`.
* We save these variables as embedded data so that they will be included in our final data file. *Make sure that any variable that you want to store is saved. You can see what variables will be stored after previewing the survey by going to the 'Results' tab in Qualtrics.*

### Choose and Display First Design

Now that you have created a profile, you can set up a web service element to choose the first design. Add a new web service element to the survey flow. You will make a PUT request to `https://[your-app].herokuapp.com/qualtrics_custom/first_design`. 

To set embedded data, you can use the 'test' feature. Importantly, add `question_no=0` to your request since this is the first question that users will see.

![image](https://user-images.githubusercontent.com/42039641/180583106-43f72806-c63f-44d0-ae37-62b969cd45bc.png)

Make sure to delete the `test` parameter from your request. This is what your Web Service element will look like after setting it up to store data.

![image](https://user-images.githubusercontent.com/42039641/190218117-09e83e03-b590-4140-bd33-8e3e5a2d3089.png)

**Notice: Make sure to set all embedded data variables after each web service. This guarantees that they will be present in your exported data.**

Now, we want to create a survey question that displays our question information. Return to the survey builder and create a new block titled 'Question 0'. Create a multiple choice question with a horizontal alignment and two questions. Add 'Which pen would you prefer?' as the question text. In the survey flow, make sure the new block comes *after* your web calls to create a profile and choose the first design.

You can insert piped text into this question which will be dynamically populated when the individual takes the survey. Note also that the 'Rich Content Editor...' is helpful for formatting text. 

For the base (treat) option, pipe the embedded text for the choice in using `${e://Field/base.choice_message_0}` (`${e://Field/treat.choice_message_0`). This is an HTML formatted table that we set up to present information in a user-friendly format. To see how this was defined, check the `choice_message()` function in `BACE/user/design_details.py`.

![image](https://user-images.githubusercontent.com/42039641/190218285-fa6ed9ac-6d93-437a-b96f-4816a6887d66.png)

After creating your question, make sure to set the recode value of the treated Option B to equal the relevant value in `answers` in `BACE/user/configuration.py`. For example, Option A will have a recode value of 0, and Option B will have a recode value of 1. Recode values can be set using the 'Recode values' tab in the side toolbar. This step is important because it ensures that answers are correctly sent back to the web application.

![image](https://user-images.githubusercontent.com/42039641/190218346-fd24b4fe-12f3-49b2-ab3d-5bc8f28d6b32.png)

You can test the survey using the 'Preview' button. Enter a survey id, and proceed to the first question. The embedded data fields will be population and displayed in the survey.

![image](https://user-images.githubusercontent.com/42039641/172410750-364ec217-27c8-4834-b5f6-56e8e3de1658.png)

### Update Posterior and Choose New Design

You can update the posterior based on the previous answer and choose a new question using a PUT call to `https://[your-app].herokuapp.com/qualtrics_custom/update_and_choose`. Return to the survey flow. Below the Question 0 block, add a new Web Service element. In our survey, the parameter `question_no` changes across web service elements. This parameter should always be the question number for the <u>next</u> question to ensure that your embedded data matches the values seen by users.

To perform a test call that populates the embedded data for Question 1, set the Request Body as:

![image](https://user-images.githubusercontent.com/42039641/190218485-880c2cc0-8916-47b6-92ec-ee8ba882cc39.png)

Make sure to set embedded data up so that it will save. Then delete the `test` parameter and update `profile_id` and `answer`.
* `profile_id` should be set as the embedded data variable `${e://Field/profile_id}`
* `answer` should be the Selected Choices Recode value for the previous question in the survey, question_0. This can be set by following the dropdown menu.

![image](https://user-images.githubusercontent.com/42039641/190218541-30d45f6d-79a7-4df4-868d-6ad0cf2ab77e.png)

Return to the Survey editor. Create a new block, Question 1, to show the new question to the user. This block will look identical to Question 0 except the answer choices should be `${e://Field/base.choice_message_1}` and `${e://Field/treat.choice_message_1}`. Remember to make sure that any question that uses embedded data from a web service comes <u>after</u> that Web Service element in the Survey Flow. Follow the same procedure to set up recode choice values.

Repeat this process for as many questions as you would like. Always, make sure to set new embedded data elements for each question that accurately reflect the question number of the following question. Additionally, make sure that recode values are properly set and that `answer` references the most recently asked question. Always delete the `test` parameter once your web service element is set up so that Qualtrics makes real queries to the database.

### Access Posterior Estimates

After the <u>final</u> BACE choice question in your survey, you can calculate and store the preliminary posterior estimates using a PUT request to `https://[your-app].herokuapp.com/qualtrics_custom/update_and_return_estimates`.

Set up a test call by including `profile_id`, `answer`, and `test` in the request body. Follow the procedure described above to store embedded data. Afterwards, delete the `test` parameter and update `profile_id` and `answer` so that the element is survey ready. The Web Service element will look like this:

![image](https://user-images.githubusercontent.com/42039641/190218637-fb0c32b7-f2b1-4630-bb38-b789ac0d1ee9.png)

In the sample survey file included, we show how to display these estimates in the final question of the survey. When performing your final analyses, we recommend estimating the posteriors using additional methods with the final observed choice data. See [Drake, Payró, Thakral, and Tô (2022)](link) and [Drake, Thakral, and Tô (2022)](link) for examples.

### Common Mistakes
* `question_no` needs to be changed for each question. It should match the embedded data variables that will appear in the <u>next</u> question that you will ask.
* Furthermore, make sure that the numbers on the embedded data variables from each call match the value of `question_no` in the body parameter for that call.
* Make sure to delete the `test` parameter immediately after setting up embedded data and preparing to deploy the survey.
* Confirm that the survey flow is correct. Web Service elements are not displayed in the survey builder, so you need to confirm that the order of everything is correct. Make sure that questions that use information from an API call appear <u>after</u> that call in the survey.
* Make sure that all embedded data variables from API calls are marked to be saved. If you do not save responses, the questions in your survey will be blank to respondents, and the values will not be saved in your data.
* If an API call is not running correctly, make sure that there are no typos or mislabeled variables in your call. Also, make sure that you are using the proper type of request mentioned in the text (e.g. GET, POST, PUT, etc.). You can directly test API calls from the Swagger UI using the process described in [[3c—Querying Your Application]] for the Qualtrics router.
