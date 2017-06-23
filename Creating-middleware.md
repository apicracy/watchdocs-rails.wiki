# Overview
Middleware has to collect all endpoint calls at test run, structurize them and send it afterwards

# Creating Report
## Report structure
Following structure contains a list of Endpoint calls that are going to send in batch (for performance reasons).

    [
      {
        "endpoint": "/users/:id", // URL Route with params in ':param_name' format
        "request": {
          "method": "GET", // HTTP Method (String Enum: "GET", "POST", "PUT", "PATCH", "DELETE")
          "headers": [ "JWT" ], // List of headers (Array of Strings)
          "body": { SANITISED_REQUEST_BODY } // See more in Body Sanitisation
        },
        "response": {
          "status": 200, // HTTP Status Code (Integer)
          "headers": [ "EXPIRATION" ], // List of headers (Array of Strings)
          "body": { SANITISED_RESPONSE_BODY } // See more in Body Sanitisation
        }
      },
      ... // Other endpoints to send in batch
    ]

### Body sanitisation
For security reasons, we can not transfer actual recorded values. Instead, we're preserving body structure, but every value is being changed to reflect its type as per example below:

REQUEST_BODY (before):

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

SANITISED_REQUEST_BODY (after):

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
Send prepared report in JSON format to `(POST) https://watchdocs-api.herokuapp.com/api/v1/reports` (Note: it may be a good idea to allow user to parameterize this URL) with `basic_auth`:

    {
      "username": USER_NAME
      "password": USER_PASSWORD
    }

# Checklist
- I'm collecting only JSON requests/responses
- I'm sending them in batches
- I'm sanitising values in JSON bodies
- I'm transforming endpoint URL to present params in `:param_name` format