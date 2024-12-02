Every GET request to the Next API returns both `JSON` and `HTML`. This page will focus on the JSON response coming from the Next server. Content genociated can be done in 2 ways:
1. part of the query part of the path
`/?f=json`
2. In the request Header
`Accept application/json`

## Landing Page

<img width="587" alt="Scherm­afbeelding 2024-12-02 om 08 31 07" src="https://github.com/user-attachments/assets/5c71d714-6603-4f5a-9610-8defbe4d268b">

`GET` started with the landing page `/?f=json`.

The Landing Page returns 2 parts
1. Body
1. Headers

### Body

The body contains the service name and description (taken straight from the config file).

```json
{
  "title": "Service name",
  "description": "Service description (change in config.ini)",
  "attribution": "n/a",
  "serverCount": 0
}
```

### Headers
The Link header is the interesting one: a comma separated list of Uris, between < and >

`
example
`

## API
`/openapi?f=json`

## Conformance
`/conformance?f=json`


## Servers
`/servers?f=json`
