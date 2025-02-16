Examples below uses sample server named `HAL9000`.
HAL9000 has 3 outputs (`PGM1`, `PGM2`, `PGM3`) and 1 input (`REC1`)

## Get available Outputs for a given Server

Request
```http
GET http://localhost:8080/v1/servers/HAL9000/outputs
```

Response: `200 OK`

Body:
```json
{
  "numberMatched": 1,
  "numberReturned": 1,
  "outputs": [
    {
      "id": "PGM1",
      "name": "PGM1",
      "state": "preview",
      "loop": "false",
      "speed": 0,
      "timeCode": "00:00:00:00",
      "userData": "",
      "videoFormat": "none",
      "onScreenDisplay": null,
      "links": [
        {
          "rel": "self",
          "title": "This document",
          "type": "application/json",
          "href": "http://localhost:8080/v1/servers/7c2e0d179228/outputs/PGM1?f=json"
        },
        {
          "rel": "alternate",
          "title": "This document as HTML",
          "type": "text/html",
          "href": "http://localhost:8080/v1/servers/7c2e0d179228/outputs/PGM1?f=html"
        }
      ]
    }
  ]
}
```

## Get Output with name PGM1

Request:
```http
GET http://localhost:8080/v1/servers/HAL9000/outputs/PGM1
```

Response: `200 OK`

Body:
```json
{
  "id": "PGM1",
  "name": "PGM1",
  "state": "preview",
  "loop": "false",
  "speed": 0,
  "timecode": "00:00:00:00",
  "format": "none"
}
```
## Modify Output named PGM1

### Load Clip and Start

Request:
```http
PATCH http://localhost:8080/v1/servers/HAL9000/outputs/PGM1
```

Body:
```json
{
  "clip": {
    "id": "1.HyperDeck0006mp4",
    "offset": {
      "seconds": 1
    },
    "duration": {
      "timecode": "00:00:01:25"
    }
  },
  "status": "start",
  "speed": 100
}
```

Response: `200 OK` 

No Body

> Both `clip`, `status` & `speed` are optional arguments (and so are `offset `and `duration `in clip)). To load only the clip, remove all other fields.

> `speed `is in %. 100 is normal forward speed, -50 goes backward at half speed.

### Jog Forward

Request:
```http
PATCH http://localhost:8080/v1/servers/HAL9000/outputs/PGM1
```

Body:
```json
{
  "jog": "+00:00:00:05"
}
```

Response: `200 OK` 

No Body

### Shuttle Forward at half Speed

Request:
```http
PATCH http://localhost:8080/v1/servers/HAL9000/outputs/PGM1
```

Body:
```json
{
  "shuttle": "-50"
}
```

Response: `200 OK` 

No Body