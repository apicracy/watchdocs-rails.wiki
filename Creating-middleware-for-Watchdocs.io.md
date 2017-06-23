# Requirements

Middleware used for integration with Watchdocs.io needs to record all request and responses made in JSON format, sanitise them, and send to watchdocs.io for further analysis.

# Process

## 1. Record JSON request and response
For each request being made to the server, you have to record request and response.

pseudocode:

    if request.json? && response.json?
      request_body = request.body
      response_body = response.body
    end


## 2. Sanitize recording
Next thing you have to do is to sanitise recording- this means removing all values and preserving structure with value types as on example below.

before:

   
## 3. Send recordings in batches to Watchdocs.io
Format your request and response:

format of a single response:

    

# Caveats