## Nexa Configuration

The Nexa configuration file ..

### Nexa.ini

#### Location

`Nexa.ini` is located at `%LOCALAPPDATA%\Pynch\Nexa\Config`

|OS|Location
|---|---
|Windows|`C:\Users\<username>\AppData\Local\Pynch\Nexa\Config`
|MacOS|`wefg`
|Linux|`er`


#### Content

```ini
[service]
name=Service name
description=Service description (change in config.ini)

[http]
root=
port=8080
keepAlive=True
keepAliveTimeout=2
maxConcurrentListeners=10

[log]
level=info

[authentication]
; Basic access authentication parameters. 
; Provide both a username and password and HTTP Basic will be activated
username=
password=

[event]
idleTimeout=2
```

## Provider Configuration

### EVS LinX

#### Allow and Deny list

##### Location

 `%ALLUSERSPROFILE%\Pynch\Nexa\Providers\EVS.LinX\Win64`

##### Content

`allowlist.cgf` contains a list of ip address that are allowed by Nexa
`denylist.cfg` contains a list of ip address that are not allowed by Nexa

Example: 

```cfg
10.10.10.9
11.11.11.10
```

### HyperDeck

#### Allow and Deny list

##### Location

 `%ALLUSERSPROFILE%\Pynch\Nexa\Providers\BlackmagicDesign.HyperDeck`

##### Content

`allowlist.cgf` contains a list of ip address that are allowed by Nexa
`denylist.cfg` contains a list of ip address that are not allowed by Nexa

Example: 

```cfg
10.10.10.9
11.11.11.10
```

