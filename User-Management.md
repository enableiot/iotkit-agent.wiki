This API handles Users

### Create a User

    Request
    POST /users
    {
        "email": "user1@example.com",
        "password": "Passw0rd"
    }
    
    Response 201 CREATED (application/json)
    { 
        email: "user1@example.com"
        id: "53e95985c8406a147700b94d"
    }

#### Results
|HTTP Response|Message|Meaning|
|-------------|-------|-------|
|400|{"code":400,"message":"Invalid request"}|Malformed JSON|
|401|Unauthorized|call over http: rather than https: -or- Authorization misspelled -or- Bearer misspelled -or- expired token -or- invalid token|
|409|{"code":2409,"message":"User already exists"}|The email address has already been used|
|400|{"code":2401,"message":"Password too Weak"}|The password does not meet the entropy requirements|

#### Notes:
1. This request does not require an authentication token. The call will be rate-limited.
2. The email address must be unique. Attempt to create a user with an existing email will return a 409: Conflict
3. There are entropy requirements for the password. Failure to meet those requirements will return a 400: Bad Request 
***

### Get User information
|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|userId|URL Slug|The ID of a user. This was returned when the user was created. If you don't have the userId but have user credentials, you can obtain an [Authorization Token](https://github.com/enableiot/iotkit-agent/wiki/Authorization-API#rest-api-for-get-a-new-authorization-token-users) and then get the [Authorization Token Info](https://github.com/enableiot/iotkit-agent/wiki/Authorization-API#rest-api-for-getting-authorization-token-info). The UserId will be the subject of the token payload. If the result body were converted to a JavaScript object, the userId would be at result["payload"]["sub"]|53e95985c8406a147700b94d|

    Request
    GET /accounts/{accountId}
    
    Response 200 OK (application/json)
    {
        "name": "sampleaccount",
        "api_key": "ZXTuelZUTf",
        "public_id": "321ef007-8449-477f-9ea0-d702d77e64b9",
        "healthTimePeriod": 86400,
        "created": 1404415261310,
        "updated": 1404415261310,
        "exec_interval": 120,
        "base_line_exec_interval": 86400,
        "cd_model_frequency": 604800,
        "cd_execution_frequency": 600,
        "data_retention": 0,
        "id": "534da46c820cb9f74a0d3de6"
    }
***

### Get Account Activation Code

The Account Activation Code is the transient activation code that can be used to activate devices for the account. It expires after one hour.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|

    Request
    GET /accounts/{accountId}/activationcode
    
    Response 200 OK (application/json)
    {
        "activationCode": "CgSVoHee",
        "timeLeft": 1404418861
    }
***

### Renew Account Activation Code

Forces the renewal of the Account Activation Code.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|

    Request
    PUT /accounts/{accountId}/activationcode/refresh
    
    Response 200 OK (application/json)
    {
        "activationCode": "bBnvBWrT",
        "timeLeft": 1404419896
    }
***

### Update an Account
|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|

    Request
    PUT /accounts/{accountId}
    {
        "name": "New Name"
    }
    
    Response 204 NO CONTENT
***

### Delete an Account.
Deletes an Account and all its data.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|
    
    Request
    DELETE /accounts/{accountId}

    Response 204 NO CONTENT