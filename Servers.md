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