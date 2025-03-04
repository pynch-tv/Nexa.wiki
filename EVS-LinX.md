## LinX

Nexa connects to EVS XT's using the EVS LinX protocol.

### Discovery
The LinX protocol will discovery all available XT's on the network and Nexa will challenge the IP of the found machines against the Allow and Deny lists.


### Provider Configuration

LinX Provider folder: `%ALLUSERSPROFILE%\Pynch\Nexa\Providers\EVS.LinX\Win64`.

File name `config.ini` (an empty config.ini is created if Nexa can't find one)

#### Allow and Deny list
Add a comma separated list of ip addresses (in v4 format) that are allowed or that need to be denied.

##### Authentication
Provide username and password in config.ini if your XT network requires authentication.

##### Example `config.ini`
```ini
[Access]
Allow=127.0.0.1, 127.0.0.2
Deny=127.0.0.3

[Authentication]
Username=
Password=
```

### Machine Configuration

When connecting to a machine for the first time, a machine config file is created.

File name is `config.Axxxxxx.ini`, where Axxxxxx is your machines unique id.

#### Media Upload (to XT)

Media can be uploaded using the API (HTTP `POST` `multipart/form-data` to `/clips` path). 

##### Inner workings
The media resource will initially be placed inside the `tmp` folder and when upload is fully completed, the file in the `tmp` folder will be moved into the ScanFolder on the XT network for the machine to pick it up.


#### Channels
When `Outputs` is empty, all Channels will be active in Nexa. The below example only allows PGM2 and PGM3 to be activated in Nexa. Same for `Inputs`.

#### Example configuration `config.Axxxxxx.ini`

```ini
[Channels]
Outputs=PGM2, PGM3
Inputs=REC3

[Media]
ScanFolder=\\127.0.0.1\ScanFolder\ToXT-A000000
ScanFolder.DONE=
ScanFolder.ERROR=
```

#### Events


#### Media Download (from XT)

No possible.