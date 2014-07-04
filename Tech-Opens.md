***Actuation***

**May 27**
>[YD] Last hour messages in the dashboard - where is it derived from? I don't think it wise to get it from non-SOR. 

>[YD] Performance metrics for load test 

>[YD] componentName exists with different dataType is not handled 
**May 8**

Where is the API for user management, rules ?

When a time series (or account) is deleted, is the data deleted or tombstoned?  All of this must be audited. Log entries are OK for 0.8, but there should be a separate audit log for 0.9.

>[YD] - currently we are implementing "full delete" of account, mainly using this mechanism for automated tests. I believe Legal/audit questions should be finalized before we define req & move to development. 

>[PH] - Currently everything is deleted. Pat has A/R to check with Vin/Mark on archive / garbage collect

[[MQTT Authorization]]

Streaming interface - I think we all agree the web should stream to the browser (using socket.io). Agreed? Will AA service also stream? If it will require polling, it would be nice to know how often data might be expected based on history. 

>[YD] - For 0.9 we would most likely be using polling. from past experience: last 15m, last hour, last 24h can be polled for delta every 5 seconds. longer period "streaming" is less relevant I think.

When someone logs in using Facebook, they are asked to create a domain name. If we keep the screen, it should be changed to ask for an account name. Does this account name need to be globally unique? I think I created two "domains" with the same name.

>[YD] - we are using a UUID for account ID that Arg generates; account name isn't globaly unique, only the e-mail 



***

***


***





I talked with Vin, and agreed to drop the term "domain". OK ?
> AA does not use domain.
> [SE] Ok. we will plan for this.

There's an page in the wiki for the user management API, but it's empty. Is there a user API?
> [SE] Yes, I'll be updating it
 
Do we still agree the catalog is a good idea? If so, Santiago, can you please define each of the fields in the JSON object and give an example, just as the analytics team did with the analytics API? Feel free to copy the table from the architecture, but please review it.
> [SE] We're working on the implementation. The API is described on [this link](Component Types Catalog). We'll be adding the PUT verb as a way of versioning. Do you agree ?

I've changed the "on" field in the architecture to be long unsigned int and hold milliseconds since 00:00:00.000 01-01-1970 - this should be consistent with analytics API. Is this also what we are doing in all the external web services?
> [SE] I think we're using EPOCH in seconds, but can be easily changed

Mark gave our API to a group to review. They had lots of feedback about wanting hierarchical URLs - like -
/accounts/{account-id}/devices/{device-id}/components/{component-id}. I'll sent it to you.
> [SE] No problem, we've used this pattern.

They feedback made me think we should be treating the components as separate resources. I know we may prefer to wait until after 0.8 or 0.9 to change it, but we only get one chance to get the API right.
> [SE] This is already changed on the Device Management API and also implemented. In fact, we've tested yesterday integrating with AA API. I can explain a little more on the meeting.

In retrospect, I think it was crazy to select devices by tag, rather than attributes. I think the selection of industrial devices needs to be more precise.
> [SE] But you're not being forced to filter by tag, right ? It's just one of the filters you can use....or a I missing something ?

Why do JSON messages in the analytics API have a “message type”. Isn't it obvious from the resource and HTTP operation?
> [SE] Yes, I also don't like it...but I assumed it was related to message classification in AKKA, or something like that.

What id and password do I need in call https://dev-analytics.us.enableiot.com/IoTRestServices. I don't see them in the public-interface config file.
> [SE] In Yesterday's integration, we've disabled it. I remember that we agreed on that the plan A was not to have security in internal communication.

Data Inquiry. Should WebSockets be used for data streaming?
> [SE] I still don't know how if AA has real data streaming (data streaming in general implies that I put a filtered search on an endpoint, and from that point on I receive all data that matches that search until I disconnect, is like a pipeline). Regardless of the interface between public API and AA API, facing to consumers should be something like websockets (or better socket.io that implements several fallback mechanisms in case websockets is not available)

As far as I know, we have not yet defined how actuators will work - both from MQTT and REST (WebSockets).
> [SE] yes, it's something that we need to think End 2 End (from agent)