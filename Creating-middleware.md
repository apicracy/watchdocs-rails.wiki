Middleware has to send recorded and sanitised requests and responses to Watchdocs.io.

# Report structure
Following structure contains a list of Endpoint calls that are going to send in batch (for performance reasons).

    [
      {
        "endpoint": "/users/:id", // URL Route with params in ':param_name' format
        "request": {
          "method": "GET", // HTTP Method (String Enum: "GET", "POST", "PUT", "PATCH", "DELETE")
          "headers": [ "JWT" ], // List of headers (Array of Strings)
          "body": { SANITIZED_REQUEST_BODY }
        },
        "response": {
          "status": 200, // HTTP Status Code (Integer)
          "headers": [ "EXPIRATION" ], // List of headers (Array of Strings)
          "body": { SANITIZED_RESPONSE_BODY }
        }
      },
      ... // Other endpoints to send in batch
    ]

This structure needs to be send collected during test run and send afterwards to `(POST) https://watchdocs-api.herokuapp.com/api/v1/reports` (Note: it may be a good idea to allow user to parameterize this URL) with `basic_auth`:

    {
      "username": USER_NAME
      "password": USER_PASSWORD
    }
