_Documentation for the `lambda-functions` directory_

Each sub-directory within the `lambda-functions` directory represents one lambda function. The `.bat` files were scripts I set up to easily upload the code to AWS Lambda. This was so I could use a editor on my computer then put the code up on AWS Lambda. Note that the code in these `.bat` files relies on the [AWS CLI](https://aws.amazon.com/cli/). You will need to get this set up and authenticated properly.

## current-state-ferries-lambda
This lambda function uses the [WSF Vessels API](http://www.wsdot.wa.gov/ferries/api/vessels/documentation/index.html) to gather information into a nice string to be read out to the user through an Alexa device. Note that this is all with respect to ferries departing Bainbridge Island. 

Key features:

* Returns a string with info about if a boat the was scheduled to depart is still at the dock.
* If there is not boat at the dock then it will return a string with info about when the next boat is expected to arrive in Bainbridge.

## ferry-skill-lambda
This is the main lamdba handler for the Alexa Skill. When the user makes a request the Alexa Skill Kit has the internal tools necessary to parse what the user is saying then I just need to point the requests to the right place. Depending on what the user asked different method will be invoked here and different information will be returned.

The `main_handler` is at the bottom then the `on_intent` method invokes different methods based off of the user's request.

I got this template from https://github.com/KeithGalli/Alexa-Python while watching [this tutorial video](https://www.youtube.com/watch?v=sj7NqS7yytw). Thank you to a fellow Keith!

## make-predictions-lambda
This lambda function also uses a departure file stored in S3 to return a string with info about the next departures or departure. This should work for any number of departures but that has not been tested heavily yet. 

Every time the user asks for a departure that wraps into a new day, predictions for that day are made and saved to S3. This makes things slow and could certainly be improved upon.

## next-departures-lambda
This lambda function uses a departure file stored in S3 to return a string with info about the next departures or departure. _The code to create this "departure file" is in the Retrieve-Schedule directory within the [project repository](https://github.com/imkacarlson/Alexa-Ferry-Skill)._

This should work for any number of departures but that has not been tested heavily yet. Also, it is important to remember the case where the schedule transitions to a new schedule. The case where a user asks for the next two departures at 11:30 PM the night before the schedule changes is not yet accounted for with this code.