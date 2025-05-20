The Server path returns 2 parts
1. Body
1. Headers

### Body

The body returns information about the server:

```json
{
  "isConnected": true,
  "id": "A000000",
  "name": "A000000",
  "title": "000000 (A000000)",
  "description": "Live production server<br><br>The XT-VIA production server is designed to meet the most demanding live broadcast production requirements, integrating all new formats and protocols from HD to 8K, SDR to HDR, and SDI to IP in a single versatile solution. Built from EVS’s live engineering expertise, XT-VIA guarantees an unmatched level of control and precision and offers a boosted capacity of up to six channels of UHD and 12+ channels of HD, making it the most powerful system on the market.",
  "manufacturer": "EVS Broadcast Equipment",
  "type": "XT-VIA",
  "softwareVersion": "03.02.01",
  "hardwareVersion": "20.06.35",
  "serial": "000000",
  "protocol": "LinX",
  "host": "10.129.245.58",
  "uptime": "PT0S",
  "image": "/img/EVS/XT-VIA.png",
  "clipCount": 185,
  "playlistCount": 0,
  "outputCount": 3,
  "inputCount": 0,
  "other": "",
  "properties": "{\"scanFolder\":\"\\\\\\\\127.0.0.1\\\\ScanFolder\\\\ToXT-A000000\"}"
}
```

### Headers

```
<http://localhost:8080/v1/servers/A000000?f=json>; rel="self"; title="This document"; type="application/json", 
<http://localhost:8080/v1/servers/A000000?f=html>; rel="alternate"; title="This document as HTML"; type="text/html",
<http://localhost:8080/v1/servers/A000000/clips>; rel="clips"; title="Clips on the server", 
<http://localhost:8080/v1/servers/A000000/playlists>; rel="playlists"; title="Playlists on the server", 
<http://localhost:8080/v1/servers/A000000/outputs>; rel="outputs"; title="Outputs of the server", 
<http://localhost:8080/v1/servers/A000000/inputs>; rel="inputs"; title="Inputs of the server", 
<http://localhost:8080/v1/servers/A000000/events>; rel="events"; type="application/json"; title="Events emitted by this server", <http://localhost:8080/v1/servers/A000000/schema>; rel="schema"; title="Schema of COM5"
```

## Clips, Playlists, Outputs and Inputs resources

To access the `Clips`, `Playlists`, `Outputs `and `Inputs`, seek the corresponding `rel=`

> Albeit the uri's to the resources are intuitive and used as literals / hardcoded in code, using the `rel=` reference allow implementation to change the path to the resource, without having to change the code of the client (or the need to hardcode).

## Events

To access a servers events, use the `rel=events`