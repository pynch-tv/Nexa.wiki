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
* Server Sent Events

## Subscribe to Nexa events

### Server Sent Events

Open a browser and point the url to `http://127.0.0.1:8080/v1/servers/A000000/subscribe`

A webpage will open an all events will scroll by

> Note: idle messages will not be visible in the webpage
