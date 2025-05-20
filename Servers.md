The Server path returns 2 parts
1. Body
1. Headers

### Body

The body returns information about the server:

```json
{
  "numberMatched": 2,
  "numberReturned": 2,
  "servers": [
    {
      "isConnected": true,
      "id": "A000000",
      "name": "XT2",
      "title": "XT2 (A000000)",
      "description": "blabla",
      "manufacturer": "EVS",
      "model": "XT-VIA",
etc
```

Content abbreviated 

### Headers

```
<http://localhost:8080/v1/servers?f=json>; rel="self"; type="application/json"; title="This document",
<http://localhost:8080/v1/servers?f=html>; rel="alternate"; type="text/html"; title="This document as HTML"
```

## Query

Example: return all servers with name XT2 or that have 2 clips

``` 
servers?q=Name eq "XT2" or clipCount eq 2&f=json
```

## Properties

Limits the outputschema to the selected properties

```
servers?properties=id,name
```

```json
{
  "numberMatched": 2,
  "numberReturned": 2,
  "servers": [
    {
      "id": "A000000",
      "name": "XT2"
    },
    {
      "id": "A000001",
      "name": "XT3"
    }
  ]
}
```

## Expand

```
servers?expand=outputs&properties=id,name
```


```json
{
  "numberMatched": 2,
  "numberReturned": 2,
  "servers": [
    {
      "id": "A000000",
      "name": "XT2",
      "outputs": {
        "PGM1": {
          "id": "PGM1",
          "name": "PGM1",
          "state": "stopped",
          "loop": "false",
          "speed": 0,
          "clip": null,
          "elapsedTime": {
            "timecode": "00:00:00:00"
          },
          "remainingTime": {
            "timecode": "00:00:00:00"
          },
          "duration": {
            "timecode": "00:00:00:00"
          },
          "userData": "",
          "videoFormat": "1080i50",
          "links": null
        }
      }
    },
    {
      "id": "A000001",
      "name": "XT3",
      "outputs": {
        "PGM1": {
          "id": "PGM2",
          "name": "PGM2",
          "state": "Stop",
          "loop": "false",
          "speed": 100,
          "clip": null,
          "elapsedTime": {
            "timecode": "00:00:13:09"
          },
          "remainingTime": null,
          "duration": null,
          "userData": "",
          "videoFormat": "1080i50",
          "links": null
        }
      }
    }
  ]
}
```
