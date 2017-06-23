# Watchdocs.io architecture overview

Watchdocs.io generates documentation based on API calls recorded from within User application. Those recordings can be made on a test run (preferably) or on a running server (staging server suggested). Before sending recorded calls to Watchdocs.io they need to be slightly transformed to ensure highest security standards (avoid sending sensitive data outside user's system). The system will track new changes based on received reports and notify a user when Endpoint becomes outdated. All endpoints not used within test run will remain untouched.

Middleware is a tool that allows you to connect your API to Watchdocs.io in order to get always up-to-date documentation. It has to be created for a technology you're using as this is the part that lives within your application. Middleware is responsible for:

- recording JSON API calls
- sanitising API call structure
- sending recorded API calls in batches in form of a Report

# Middleware for Reports generation

Middleware should allow a user to specify his _APP_ID_ and _APP_SECRET_ to be recognised within Watchdocs.io system. Its installation should be restricted to a bare minimum. It should allow User to record API calls from a running server, or from running tests. All API calls should be formatted to Report structure and send on the Watchdocs.io reports endpoint.

## Report structure
Following structure contains a list of API calls that are going to be sent in batch (for performance reasons).

    [
      {
        "endpoint": "/users/:id", // URL Route with params in ':param_name' format
        "request": {
          "method": "POST", // HTTP Method (String Enum: "GET", "POST", "PUT", "PATCH", "DELETE")
          "body": { "username": "string" } // SANITISED_REQUEST_BODY - See more in Body sanitisation
          "query_string_params": { "id": "string" } // QUERY_STRINGS - See more in Query strings structure
        },
        "response": {
          "status": 200, // HTTP Status Code (Integer)
          "body": { "username": "string"} // SANITISED_RESPONSE_BODY - See more in Body sanitisation
        }
      },
      ... // Rest of API calls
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

### Query strings structure
As URL query strings can be more complicated and nested, we need to parse them to following structure:

example URL:
    
    /login?rapidView=9&view=detail&selectedIssue=TUT-228&sort[column]=12&sort[order]=ASC

result structure:

    {
       "rapidView": "number",
       "view": "string",
       "selectedIssue": "string",
       "sort": {
         "column": "number",
         "order": "string"
       }
     }

## Report submission
Send prepared report in JSON format to `(POST) https://watchdocs-api.herokuapp.com/api/v1/reports` (Note: it may be a good idea to allow user to parameterize this URL) with `basic_auth` where username is _APP_ID_ and password is _APP_SECRET_

_CURL example:_

    curl
      --verbose
      --data 'REPORT_DATA'
      --user 'APP_ID:APP_SECRET'
      --header "Content-Type: application/json"
      --request "POST" "https://watchdocs-api.herokuapp.com/api/v1/reports"

# Checklist
- I'm collecting only JSON requests/responses
- I'm sending them in batches at test run
- I'm sending them on running server in intervals / or when collected X calls
- I'm sanitising values in JSON bodies
- I'm transforming endpoint URL to present params in `:param_name` format
- I'm informing user that Report has been sent

Implementations:
* https://github.com/apicracy/watchdocs-rails - watchdocs gem for Ruby on Rails