## Get events exposed by a server

**Request:**
```http
GET http://127.0.0.1:8080/v1/servers/A000000/events
```
`No Body`

**Response** 

`200 OK`

Body:
```json
{
  "id": "A000000",
  "events": [
    {
      "rel": "ws",
      "type": "application/json",
      "title": "Nexa events using WebSocket",
      "href": "ws://localhost:8080/v1/servers/A000000/subscribe"
    },
    {
      "rel": "sse",
      "type": "text/event-stream",
      "title": "Nexa events using Server-Sent Events",
      "href": "http://localhost:8080/v1/servers/A000000/subscribe"
    }
  ]
}
```

The service exposes 2 types of events streams:
* WebSocket
* Server-Sent-Events (SSE)

## Subscribe to Nexa events

### Server Sent Events

Open a browser and point the url to `http://127.0.0.1:8080/v1/servers/A000000/subscribe`

A webpage will open an all events will scroll by

> Note: idle messages will not be visible in the webpage

After subscribing to events, Nexa will send asynchronous messages over SSE or/and WebSockets. The format of these messages are described here.

## Messages from a Collection
Collections in Nexa includes `Clips`, `Playlists`, `Outputs` and `Inputs`

### Schema

```yaml
---
timeStamp:
  type: string
  format: date-time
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