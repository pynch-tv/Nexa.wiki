Nexa communicates with HyperDecks over the Blackmagic Design HyperDeck protocol.

### Discovery
The HyperDeck protocol will discovery all available HyperDecks on the network (using the Bonjour/mDNS protocol) and Nexa will challenge the IP of the found machines against the Allow and Deny lists.

![Screenshot 2025-02-16 211708](https://github.com/user-attachments/assets/1104f8e1-4096-4961-a42e-0eabf6db434c)

### Configuration

The HyperDeck devices can be configured using the HyperDeck Setup application provided by Blackmagic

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

