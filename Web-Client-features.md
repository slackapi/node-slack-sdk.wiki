An overview of features of the `WebClient` object beyond making simple HTTP requests. Some of these features may not be exclusive to the Web Client.

*  **Automatic Retries**: The client will automatically retry messages when the request fails, the response indicates being rate-limited (respecting the server's `Retry-After` header), the response is a Platform error (`ok: false`), or general server errors.
*  **Proxy Support**: Exposes an API to [`HttpsProxyAgent`](https://www.npmjs.com/package/https-proxy-agent) to create an alternative `transport` in order to proxy traffic via another HTTP server. This currently only supports HTTP tunnels.
*  **Request Queuing**: Manages a queue of requests in order to conserve resources and to implement automatic retries.
*  **Decorated Responses**: Values that are returned as part of headers such as `X-Oauth-Scopes` and `X-Accepted-Oauth-Scopes` are added onto the JSON response as properties (as `scopes` and `acceptedScopes`)

**NOTE**: this is a WIP, feel free to contribute edits.

**TODO** investigate if platform error responses (`ok: false`) are actually retried, and should they be? 