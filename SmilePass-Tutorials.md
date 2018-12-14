# Initialization

### Step 1. Instantiate SmilePass client

Create an instance of SmilePass rest client and pass API Key as follows:

`let smilePassObject = try SmilePassClient(apiKey: "API_KEY")`

### Step 2. Handle ClientException

You need to handle ClientException for creating an instance and calling any method of SmilePass
    
    do {
        let smilePassObject = try SmilePassClient(apiKey: "")
    } catch ClientException.invalidAPIKeyError {
        print("API key should not be blank")
    }

**Exception**

This method will throw an exception `ClientException.invalidAPIKeyError` if the API key is passed as blank.

***

# Registration

***

# Verification