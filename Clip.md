## Get clip info
```http
GET http://localhost:8080/v1/servers/A000000/clips/000000A
```

## Download a clip (as mp4)

> Not all videoservers allow clips to be downloaded!

HTTP content negociation mp4

```http
GET http://localhost:8080/v1/servers/A000000/clips/000000A?f=mp4
```

## Delete a clip

```http
DELETE http://localhost:8080/v1/servers/A000000/clips/000000A
```
