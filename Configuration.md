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
[service]
; name and description are used by Nexa at the top of html responses. Makes the service recognizable to users
name=Service name
description=Service description (change in config.ini)

[http]
; Nexa will bind to all available IP's on a machine.
;
; Root path of the service
; if left empty, the service http://localhost:8080/v1
; if filled out, it will be place in between the port number and the /version.
;   root=acme/unit11
; will result in a serviceUrl: http://localhost:8080/acme/unit11/v1
root=
; Port used by the service. Defaults 8080
port=8080
; Keep the connection open for faster consecutive API calls. Used together with keepAliveTimeout
keepAlive=True
; An integer that is the time in seconds that the host will allow an idle connection to remain open before it is closed.
; A connection is idle if no data is sent or received by a host. A host may keep an idle connection open for longer than
; timeout seconds, but the host should attempt to retain a connection for at least timeout seconds. Defaults to 2 (seconds)
; (0 will disable keepAlive)
keepAliveTimeout=2
; Nexa will spawn 10 listeners, ready to accept connections. Defaults to 10.
maxConcurrentListeners=10

[log]
; Valid levels are: trace, debug, info, warn, error, fatal, off
level=info

[authentication]
; Basic access authentication parameters. 
; HTTP Basic will be activated if both a username and password are filled in
username=
password=

[event]
; emits an idle message on both SSE and WebSocket, indicating that Nexa is alive
idleTimeout=2
```

## Provider Configuration

* [EVS LinX](https://github.com/pynch-tv/Nexa/wiki/EVS-LinX)
* [HyperDeck](https://github.com/pynch-tv/Nexa/wiki/HyperDeck)
