## Get events exposed by Nexa

> Currently all events emitted by the server are rolled up in this endpoint. Future release might make events available per server.

**Request:**
```http
GET http://localhost:8080/v1/events
```
`No Body`

**Response** 

`200 OK`

Body:
```json
{
  "events": [
    {
      "rel": "*",
      "type": "application/json",
      "title": "Nexa wide events using WebSocket",
      "href": "ws://127.0.0.1:8080/v1/subscribe"
    },
    {
      "rel": "*",
      "type": "text/event-stream",
      "title": "Nexa wide events using Server-Sent Events",
      "href": "http://127.0.0.1:8080/v1/subscribe"
    },
    {
      "rel": "*",
      "type": "text/html",
      "title": "Html page with sse",
      "href": "http://127.0.0.1:8080/v1/subscribe"
    }
  ]
}
```

The service exposes 2 types of events streams:
* WebSocket
* Server Sent Events

## Subscribe to Nexa events

### Server Sent Events

Open a browser and point the url to `http://localhost:8080/v1/subscribe`
A webpage will open an all events will scroll by

> Note: idle messages will not be visible in the webpage
