> TODO: still needs sequence diagram

During the initial connection to the server, device sends its registration information, basic capabilities, metrics metadata and configuration to the `/server/registration` topic. This step is used to inform the server of what services it will require and how to attach device submissions to supported services.

> Note, in case of services or metrics that have been made available after registration a re-registration message should be sent from the device to the server.

## Topics

Registration is published to

    /server/registration

Response sent to 

    /server/registration_status

> TODO: Review if we need to add the device_id on the "/server/registration_status/” topic in order to send the results only to the device that has started the registration request.

Mandatory fields for message are:

* `protocol_version` – currently use 1
* `timestamp` – in milliseconds from EPOCH
* `sender_id` – the gateway_id (usually MAC address)
* `msg_type` – possible values: 
    * `device_registration_msg` – for new device or no change
    * `device_capability_registration_msg` – for all type of changes (`property`, `metric`, `service`, etc…) 

The following 2 properties:

    hardware_vendor
    hardware_model

Each registration must contain at least one peripheral that is the gateway; identified by:

* `uuid` – (self)
* `type` – (gateway)

Each peripheral can have one or more services – key is name & version. Service metadata contains device capabilities and metrics. Mandatory fields are:

    loaded
    enabled

Metrics contain 4 mandatory fields:

    units
    data_type (Possible values: float, boolean, integer, string)
    items (Always use 1)
    name

## Registration example 

    {
      "protocol_version": "1.0",
      "timestamp": "<timestamp in miliseconds>",
      "sender_id": "<device_id>",
      "msg_type": "device_registration_msg",
      "properties": {
        "hardware_vendor": "vendor",
        "hardware_model": "hardware",
        "Model Name": "Outside Sensor",
        "Firmware Version": "1.0.0.1"
      },
      "peripherals": [
        {
          "uuid": "self",
          "type": "gateway",
          "properties": {},
          "services": [
            {
              "name": "service1",
              "version": "1.0"
            }
          ]
        }
      ],
      "service_metadata": [
        {
          "loaded": true,
          "capabilities": [],
          "enabled": true,
          "name": "service1",
          "version": "1.0",
          "metrics": [
            {
              "units": "Celsius",
              "data_type": "float",
              "items": 1,
              "name": "Temperature"
            },
            {
              "units": "%",
              "data_type": "float",
              "items": 1,
              "name": "Humidity"
            }
          ]
        }
      ]
    }

## Registration response
After device sends registration message to the broker it is handled by the cloud and a matching account is identified. Incase of successful matching account to Gateway a "true" status response is being sent back to the gateway.

    {
    "response": {
        "device_id": "<gatewayID>",
        "account_id": "<account_id>",
        "status": true
    },
    "msg_type": "device_registration_status_msg",
    "sender_id": "SVUUID00000001",
    "timestamp": "timestamp in miliseconds from EPOCH"
    }

    





