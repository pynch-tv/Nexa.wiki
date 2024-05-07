One Event service (WebSocket) is started when starting Nexa.

# Getting the endpoint of the Event service

`curl -d "{\"topic\": \"all\"}" -X POST http://<yourip>:<your port>/v1/servers/<servername>/subscribe`

response:

`{"eventServiceUrl":"[ws://<your ip>:63620](ws://<yourip>:<your port>/acme/unit11/v1)"}`

**Note:** this uses the exact same serviceUrl as the service itself. Only 1 port number is used for both the service and the event service. Very handly.

# Event service output