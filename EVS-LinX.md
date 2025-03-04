## LinX

Nexa connects to EVS XT's using the EVS LinX protocol.

### Discovery
The LinX protocol will discovery all available XT's on the network and Nexa will challenge the IP of the found machines against the Allow and Deny lists.


### Provider Configuration

This configuration is across all discovery machines on the network.

#### Configuration file

##### Authentication
Provide username and password in config.ini if your XT network needs authentication.

#### Allow and Deny list

##### Location

Both `allowlist.cgf` and `denylist.cfg` are location in the LinX Provider folder:
 `%ALLUSERSPROFILE%\Pynch\Nexa\Providers\EVS.LinX\Win64`

##### Content

`allowlist.cgf` contains a list of ip address that are allowed by Nexa
`denylist.cfg` contains a list of ip address that are not allowed by Nexa

Example: 

```cfg
10.10.10.9
11.11.11.10
```

### Machine Configuration

When connecting to a machine for the first time, a config file is created.

#### Media Upload (to XT)

Media can be uploaded using the API (HTTP `POST` to `/clips` path). The media resource will be placed inside a folder (ScanFolder, see below) on the XT network for the machine to pick it up.


#### Channels
When `Outputs` is empty, all Channels will be active in Nexa. The below example only allows PGM2 and PGM3 to be activated in Nexa. Same for `Inputs`.

#### Example configuration `config.Axxxxxx.ini`

```ini
[Channels]
Outputs=PGM2,PGM3
Inputs=REC3

[Media]
ScanFolder=\\127.0.0.1\ScanFolder\ToXT-A000000
ScanFolder.DONE=
ScanFolder.ERROR=
```

#### Events


#### Media Download (from XT)

No possible.