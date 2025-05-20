## Overview

### Format
Consistent across the NexA API is how to request information in `json `or `html`

* To request json : `f=json`
* To request html : `f=html`

Example:

Get all outputs of a server in json:

`{{base_url}}/servers/{{server}}/outputs?f=json`

### Headers

```http
API-Version: 1.5.9052
Link: <http://192.168.0.142:8080/v1?f=json>; rel="self"; type="application/json"; title="This document", <http://192.168.0.142:8080/v1?f=html>; rel="alternate"; type="text/html"; title="This document as HTML", <http://192.168.0.142:8080/v1/conformance>; rel="conformance"; type=""; title="conformance classes implemented by this audioVideoServer", <http://192.168.0.142:8080/v1/openapi.json>; rel="service-desc"; type="application/json"; title="Definition of the API in OpenAPI 3.0", <http://192.168.0.142:8080/v1/openapi.yaml>; rel="service-desc"; type="application/vnd.oai.openapi+json;version=3.0"; title="Definition of the API in OpenAPI 3.0", <http://192.168.0.142:8080/v1/servers>; rel="data"; type=""; title="Access the server collection"
Content-Type: application/json
Content-Length: 119
Connection: Close
Date: Wed, 16 Oct 2024 14:06:10 GMT
```

The `Link` header contains some interesting links:

```
<http://192.168.0.142:8080/v1?f=json>; rel="self"; type="application/json"; title="This document",
<http://192.168.0.142:8080/v1?f=html>; rel="alternate"; type="text/html"; title="This document as HTML", 
<http://192.168.0.142:8080/v1/conformance>; rel="conformance"; type=""; title="conformance classes implemented by this audioVideoServer",
<http://192.168.0.142:8080/v1/openapi.json>; rel="service-desc"; type="application/json"; title="Definition of the API in OpenAPI 3.0",
<http://192.168.0.142:8080/v1/openapi.yaml>; rel="service-desc"; type="application/vnd.oai.openapi+json;version=3.0"; title="Definition of the API in OpenAPI 3.0",
<http://192.168.0.142:8080/v1/servers>; rel="data"; type="servers"; title="Access the server collection"
```

> Do not hardcode the paths to the api or server in your application, instead get the path from the links received from the landing page. 

So to get the URI of `servers`, search the list of returned URIs where `rel` equals `"data"`