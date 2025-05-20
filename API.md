The Nexa API is self describing, through the /api path

The API description is available in 3 flavours:

* yaml
* json
* html (swagger style)

## yaml return: 

`{{base_url}}/openapi?f=yaml` or `{{base_url}}/openapi.yaml`

```yaml
openapi: 3.0.3
info:
  title: AudioVideo Server API
  description: A RESTful API to control TV broadcast audio video servers
  contact:
    name: Pynch
    url: https://pynch.tv
    email: info@pynch.tv
  license:
    name: CC-BY 4.0 license
    url: https://creativecommons.org/licenses/by/4.0/
  version: 1.0.0
servers:
- url: "{protocol}://{host}:{port}{path}"
  variables:
    protocol:
      default: http
      enum:
```

## json return:

`{{base_url}}/openapi?f=json` or `{{base_url}}/openapi.json`

```json
{
  "openapi": "3.0.3",
  "info": {
    "title": "AudioVideo Server API",
    "description": "A RESTful API to control TV broadcast audio video servers",
    "contact": {
      "name": "Pynch",
      "url": "https://pynch.tv",
      "email": "info@pynch.tv"
    },
    "license": {
      "name": "CC-BY 4.0 license",
      "url": "https://creativecommons.org/licenses/by/4.0/"
    },
```

## html return:

`{{base_url}}/openapi?f=html` or `{{base_url}}/openapi.html`

![image](https://github.com/user-attachments/assets/2a25558a-f973-4967-af99-59e9fe7f572e)