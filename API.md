# API

The API is the primary way of using [heartbeat.sh](https://heartbeat.sh) after you've set up your server.

Use `https://{your-subdomain}.heartbeat.sh/` as the base URL for all requests.

### Sending Heartbeats

* Endpoint: `beat/{name}`
* Methods: `POST`, `PUT`
* Query:
  * `warning`: `string` or `int`; optional

    The warning timeout as an integer containing seconds or a string which can be parsed to seconds. Defaults to one minute if not specified.
  * `error`: `string` or `int`; optional

    The error timeout as an integer containing seconds or a string which can be parsed to seconds. Defaults to 5 times the warning timeout if not specified.
* CURL Example: `curl -X POST 'https://example.heartbeat.sh/beat/example:docs?warning=1d2h3m4s&error=4d3h2m1s'`
* Response Example:
  ```JSON
  {
    "Name": "example:docs",
    "Warning": 93784,
    "Error": 356521,
    "Age": 0,
    "Status": "OK",
    "LastBeat": "2020-08-27T07:40:16.995067227Z"
  }
  ```

Adds or updates a heartbeat specified by `{name}`.
The name may contain alphanumeric characters, `-`, `_`, or `:`. Using `:` is a nice way to set up tags or namespaces for your heartbeats.
For existing heartbeats, `warning` or `error` won't override the timeouts if left unspecified.
