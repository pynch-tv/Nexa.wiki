An Event service (WebSocket) is started for every server Nexa connects to. So if you connect to 2 EVS XT's, 2 Event services will be started, each running on a unique WebSocket port.

# Getting the endpoint of the Event service

`curl -d "{\"topic\": \"all\"}" -X POST http://<yourip>:8080/v1/servers/<servername>/subscribe`

response:

`{"eventServiceUrl":"ws://<your ip>:63620"}`

**Note:** the port number ([Ephemeral port](https://en.wikipedia.org/wiki/Ephemeral_port)) of the event service will change every time the application is started and is not persistent. So do not store this value, but request the address when you connect to Nexa (per Server exposed by Nexa).

# Event service output