# Overview
Middleware has to collect all endpoint calls at test run, structurize them and send afterwards to Watchdocs.io for further analysis. It should allow a user to specify his _APP_ID_ and _APP_SECRET_ to be recognised within Watchdocs.io system. The system will track new changes and notify a user. All endpoints not used within test run will remain untouched.

# Creating Report
## Report structure
Following structure contains a list of API calls that are going to be sent in batch (for performance reasons).

    [
      {
        "endpoint": "/users/:id", // URL Route with params in ':param_name' format
        "request": {
          "method": "POST", // HTTP Method (String Enum: "GET", "POST", "PUT", "PATCH", "DELETE")
          "headers": [ "JWT" ], // List of headers (Array of Strings)
          "body": { "username": "string" } // SANITISED_REQUEST_BODY - See more in Body Sanitisation
        },
        "response": {
          "status": 200, // HTTP Status Code (Integer)
          "headers": [ "EXPIRATION" ], // List of headers (Array of Strings)
          "body": { "username": "string"} // SANITISED_RESPONSE_BODY - See more in Body Sanitisation
        }
      },
      ... // Reft of API calls
    ]

### Body sanitisation
For security reasons, we can not transfer actual recorded values. Instead, we're preserving body structure, but every value is being changed to reflect its type as per example below:

_REQUEST_BODY (before):_

    [
      {
        "name": "John Doe",
        "age": 29,
        "weight": 34.5,
        "hobbies": [ "guitar", "hiking" ],
        "address": {
          "city": "Eugene",
          "zip-code": 97401
        }
      }
    ]

_SANITISED_REQUEST_BODY (after):_

    [
      {
        "name": "string",
        "age": "number",
        "weight": "number",
        "hobbies": ["string", "string"],
        "address": {
          "city": "string",
          "zip-code": "number"
        }
      }
    ]

## Report submission
Send prepared report in JSON format to `(POST) https://watchdocs-api.herokuapp.com/api/v1/reports` (Note: it may be a good idea to allow user to parameterize this URL) with `basic_auth` where username is _APP_ID_ and password is _APP_SECRET_

_CURL example:_

    curl
      --verbose
      --data 'REPORT_DATA'
      --user 'APP_ID:APP_SECRET'
      --request "POST" "https://watchdocs-api.herokuapp.com/api/v1/reports"

# Checklist
- I'm collecting only JSON requests/responses
- I'm sending them in batches at test run
- I'm sanitising values in JSON bodies
- I'm transforming endpoint URL to present params in `:param_name` format
- I'm informing user that Report has been sent