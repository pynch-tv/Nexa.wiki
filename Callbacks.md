After subscribing to events, Nexa will send asynchronous messages over SSE or/and WebSockets. The format of these messages are described here.

## Messages from a Collection
Collections in Nexa includes `Clips`, `Playlists`, `Outputs` and `Inputs`

### Schema

```json
{
  "timeStamp": { "type": "string", "format": "date-time" },
  "manufacturer": { "type": "string" },
  "server": { "type": "string" },
  "topic": { "type": "object", "properties": { "name": { "type": "string" } } },
  "action": { "type": "string" },
  "data":
    {
      "type": "array",
      "items":
        {
          "type": "object",
          "properties":
            { "id": { "type": "string" }, "name": { "type": "string" } },
        },
    },
}
```

### Examples

```json
{
  "timeStamp": "2025-03-04T21:13:16.2884963+01:00",
  "manufacturer": "EVS",
  "server": "A000000",
  "topic": {
    "name": "clips"
  },
  "action": "add",
  "data": [
    {
      "id": "000000A",
      "name": "Clip1"
    },
    {
      "id": "000000B",
      "name": "Clip2"
    }
  ]
}
```

## Messages from singular objects
A singular object in Nexa includes `Server`, `Clip`, `Playlist`, `Output` and `Input`

### Schema
```json
{
  "timeStamp": { "type": "string", "format": "date-time" },
  "manufacturer": { "type": "string" },
  "server": { "type": "string" },
  "topic": { "type": "object", "properties": { "name": { "type": "string" } } },
  "action": { "type": "string" },
  "data":
    {
      "type": "array",
      "items":
        {
          "type": "object",
          "properties":
            { "id": { "type": "string" }, "name": { "type": "string" } },
        },
    },
}
```

### Examples
```json
{
  "timeStamp": "2025-03-04T21:13:16.2889667+01:00",
  "manufacturer": "EVS",
  "server": "A000000",
  "topic": {
    "name": "outputs"
  },
  "action": "add",
  "data": [
    {
      "id": "PGM1",
      "name": "PGM1"
    }
  ]
}
```