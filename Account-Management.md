This API handles Accounts and User related operations

### Create an Account
|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer eyJ0eXAi....|
|Content-Type|HTTP Header|Type of body content|application/json|

    Request
    POST /accounts
    {
        "name": "AccountName"
    }
    
    Response 201 CREATED (application/json)
    { 
        "name":"New Name",
        "healthTimePeriod":86400,
        "created":1406919627586,
        "updated":1406919627586,
        "exec_interval":300,
        "base_line_exec_interval":86400,
        "cd_model_frequency":604800,
        "cd_execution_frequency":600,
        "data_retention":0,
        "id":"20a68691-32b7-4da6-8b2a-8521ea7b864f"}'
    }
***

### Get Account information
|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|Content-Type|HTTP Header|Type of body content|application/json|
|accountId|URL Slug|The ID of an Account. In order to obtain the Account Id, we need first obtain an [Authorization Token](https://github.com/enableiot/iotkit-agent/wiki/Authorization-API#rest-api-for-get-a-new-authorization-token-users) and then get the [Authorization Token Info](https://github.com/enableiot/iotkit-agent/wiki/Authorization-API#rest-api-for-getting-authorization-token-info)|534da46c820cb9f74a0d3de6|

    Request
    GET /accounts/{accountId}
    
    Response 200 OK (application/json)
    {
        "name": "AccountName",
        "healthTimePeriod": 86400,
        "created": 1404415261310,
        "updated": 1404415261310,
        "exec_interval": 120,
        "base_line_exec_interval": 86400,
        "cd_model_frequency": 604800,
        "cd_execution_frequency": 600,
        "data_retention": 0,
        "id": "321ef007-8449-477f-9ea0-d702d77e64b9"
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
|Content-Type|HTTP Header|Type of body content|application/json|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|

    Request
    PUT /accounts/{accountId}
    {
        "name": "NEWAccountName",
        "healthTimePeriod": 86400,
        "created": 1404415261310,
        "updated": 1404415261310,
        "exec_interval": 120,
        "base_line_exec_interval": 86400,
        "cd_model_frequency": 604800,
        "cd_execution_frequency": 600,
        "data_retention": 0,
        "id": "321ef007-8449-477f-9ea0-d702d77e64b9"
    }
    
    Response 200 OK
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