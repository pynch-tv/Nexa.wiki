After subscribing to events, Nexa will send asynchronous messages over SSE or/and WebSockets. The format of these messages are described here.

## Messages from a Collection
Collections in Nexa includes `Clips`, `Playlists`, `Outputs` and `Inputs`

### Schema

```yaml
---
timeStamp:
  type: string
  format: date-time
manufacturer:
  type: string
  enum:
    - EVS
server:
  type: string
topic:
  type: object
  properties:
    name:
      type: string
    enum:
      - clips
      - outputs
      - inputs
      - playlists
action:
  type: string
  enum:
    - add
    - remove
data:
  type: array
  items:
    type: object
    properties:
      id:
        type: string
      name:
        type: string
```

### Example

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

```yaml
---
timeStamp:
  type: string
  format: date-time
manufacturer:
  type: string
  enum:
    - EVS
server:
  type: string
topic:
  type: object
  properties:
    name:
      type: string
      enum:
        - clip
        - output
        - input
        - playlist
    id:
      type: string
action:
  type: string
  enum: 
    - change
data:
  type: object
  properties:
    property:
      oneOf:
        - type: string
        - type: integer
```

### Example
```json
{
  "timeStamp": "2025-03-04T21:29:13.8892724+01:00",
  "manufacturer": "EVS",
  "server": "A000000",
  "topic": {
    "name": "output",
    "id": "PGM2"
  },
  "action": "change",
  "data": {
    "state": "Ready", "mode": "Clip", "speed":0
  }
}
```

https://github.com/pynch-tv/Nexa-API/blob/e0508463ebb388fb5f5de5b01cfa039f2a897f93/src/nexa-api.yaml#L2915
