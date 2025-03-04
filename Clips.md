## Getting clip list (clips)

```http
GET http://localhost:8080/v1/servers/A000000/clips
```

Response: `200 OK`

```json
{
  "numberMatched": 185,
  "numberReturned": 185,
  "clips": [
    {
      "id": "000000A",
      "name": "REC1",
      "userData": "",
      "label": "]tSFq^Yt 0",
      "keywords": [
        "LDT Keyword"
      ],
      "videoFormat": "PAL",
      "begin": {
        "timecode": "00:00:00:04"
      },
      "duration": {
        "timecode": "00:00:07:12"
      },
      "links": [
        {
          "rel": "self",
          "title": "This document",
          "type": "application/json",
          "href": "http://localhost:8080/v1/servers/A000000/clips/000000A?f=json"
        },
        {
          "rel": "alternate",
          "title": "This document as HTML",
          "type": "text/html",
          "href": "http://localhost:8080/v1/servers/A000000/clips/000000A?f=html"
        }
      ]
    },
    {
      "id": "000000B",
      "name": "REC2",
      "userData": "",
      "label": "]tSFq^Yu 0",
      "keywords": [],
      "videoFormat": "PAL",
      "begin": {

```

## Getting 1 clip 
```http
GET http://localhost:8080/v1/servers/A000000/clips/000000A
```

## Uploading a (new) clip

### MultiPart Form

### Binarcy file
> deprecated