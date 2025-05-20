Examples below uses sample server named `A000000`.
A000000 has 3 outputs (`PGM1`, `PGM2`, `PGM3`) and 1 input (`REC1`)

## Get available Outputs for a given Server

Request
```http
GET http://localhost:8080/v1/servers/A000000/outputs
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
          "href": "http://localhost:8080/v1/servers/A000000/outputs/PGM1?f=json"
        },
        {
          "rel": "alternate",
          "title": "This document as HTML",
          "type": "text/html",
          "href": "http://localhost:8080/v1/servers/A000000/outputs/PGM1?f=html"
        }
      ]
    }
  ]
}
```
