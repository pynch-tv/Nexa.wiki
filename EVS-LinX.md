## LinX

Nexa connects to EVS XT's using the EVS LinX protocol.

### Discovery
The LinX protocol will discovery all available XT's on the network and Nexa will challenge the IP of the found machines against the Allow and Deny lists.


### Configuration

XT's machines are configured using ...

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

### Configuration per XT

#### Media Upload (to XT)

Media can be uploaded using the API (HTTP `POST` to `/clips` path). The media resource will be placed inside a dedicated folder on the XT network for the machine to pick it up.

#### Dedicated folder configuration

#### Events


#### Media Download (from XT)

No possible.