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

## Get clip info
```http
GET http://localhost:8080/v1/servers/A000000/clips/000000A
```

## Uploading a (new) clip

### MultiPart Form

### Binarcy file
> deprecated

## Download a clip (as mp4)

> Not all videoservers allow clips to be downloaded!

HTTP content negociation mp4

```http
GET http://localhost:8080/v1/servers/A000000/clips/000000A?f=mp4
```

## Query

Example: return all clips with name A12

``` 
clips?q=Name eq "A12"
```

## Properties

Limits the outputschema to the selected properties

```
clips?properties=id,name
```

```json
{
  "numberMatched": 2,
  "numberReturned": 2,
  "clips": [
    {
      "id": "A000000",
      "name": "A000000"
    },
    {
      "id": "A000001",
      "name": "A000001"
    }
  ]
}
```
