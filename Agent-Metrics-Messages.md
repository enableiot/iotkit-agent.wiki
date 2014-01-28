Topic format: 

    /server/metric/<account_id>/<device_id>

Example: 

    /server/metric/intel_aa/ 00-21-CC-62-AA-B4) 

    
JSON input format as follows: 

* Msg_type: `metrics_msg`
* 1 gateway `per message`
* Supports multiple: `data_source`, `metric`, `values` in 3 different arrays 

## Format example: 

    {
      "msg_type": "metrics_msg",
      "sender_id": "<GatewayID>",
      "account_id": "<ACCOUNT NAME>",
      "timestamp": "<milliseconds from EPOCH>",
      "data_source": [
        {
          "name": "<Data source1>",
          "metrics": [
            {
              "name": "<Metric Name1>",
              "sample": [
                {
                  "value": "<Value>",
                  "timestamp": "<milliseconds from EPOCH>"
                }
              ]
            },
            {
              "name": "<Metric Name2>",
              "sample": [
                {
                  "value": "<Value>",
                  "timestamp": "<milliseconds from EPOCH>"
                }
              ]
            },
            {
              "name": "<Metric Name3>",
              "sample": [
                {
                  "value": "<Value>",
                  "timestamp": "<milliseconds from EPOCH>"
                }
              ]
            }
          ]
        }
      ]
    }
