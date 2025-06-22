## Nexa Configuration

The Nexa configuration file ..

### Nexa.ini

#### Location

`Nexa.ini` is located at `%LOCALAPPDATA%\Pynch\Nexa\Config`

|OS|Location
|---|---
|Windows|`C:\Users\<username>\AppData\Local\Pynch\Nexa\Config`
|MacOS|`<todo>`
|Linux|`<todo>`


#### Content

```ini
; The service name is used in the headers of the html pages instead of the formal 
; url. Name and description are purely informative.
[service]
name=Service name
description=Service description (change in config.ini)

; The root identifies the service in every request. If the service name is set to 
; /car/23 the service will be http:/0.0.0.0/car/23/v1
; By default the service name is left blank. The service description appears on 
; the landing page of the service.
; The port is typically 80 or 8080.
; The keepAliveTimeout time (in seconds) keeps the connection open after the 
; request is done. Subsequent HTTP don't need a new connection, but use the 
; existing connection.
; The maxConcurrentListeners number is the max amount of concurrent request that 
; can be made at the same time.
; The channel can be bound and unbound. Bound: inherently provides thread-safe 
; asynchronous communication with a limited number of consurrent listeners, 
; Unbound can hold any number of connections.
[http]
root=
port=8080
keepAlive=True
keepAliveTimeout=2
maxConcurrentListeners=10
channel=bound

; Log levels: fatal, error, warn, info, debug, trace
[log]
level=info

; Resources can be protected against unauthorized use by requiring the client to 
; first authenticate before being granted access. When a client attempts to access 
; a resource without first authenticating, the server may return a 401 
; Unauthorized HTTP status code. Included as part of the HTTP response will be the 
; HTTP WWW-Authenticate response header, which will inform the client what 
; authorization methods it supports.
; Supported authentication schemes: basic access authentication 
[authentication]
method=

[basic access authentication]
username=
password=

[event]
idleTimeout=2

; Help secure Express apps by setting HTTP response headers.
[security]
usehelmet=False

; By default, Nexa will only respond with 100 results matching your filtering 
; parameters, even though there would be more matches to your query. You can 
; increase this by setting the limit parameter. The limit can be a maximum of 1000 
; for a single request.
[limits]
clips=10
codelists=10
inputs=10
outputs=10
playlists=10
providers=10
servers=10
```

## Provider Configuration

* [EVS LinX](https://github.com/pynch-tv/Nexa/wiki/EVS-LinX)
* [HyperDeck](https://github.com/pynch-tv/Nexa/wiki/HyperDeck)
