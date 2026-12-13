# BSL_HTTP

**BSL_HTTP** is a native HTTP library for the **Bonezegei Scripting Language (BSL)**. It provides HTTP servers and clients, HTTPS, WebSockets, Server-Sent Events (SSE), file transfers, and OAuth 2 helpers.

## Table of Contents

- [Installation](#installation)
- [Getting Started](#getting-started)
- [Examples](#examples)
- [API Reference](#api-reference)
- [Callbacks](#callbacks)
- [Protocol and Security Notes](#protocol-and-security-notes)
- [License and Author](#license-and-author)

## Installation

Install the HTTP library and its native module for your platform, then include its BSL wrapper:

```javascript
include("lib/http.bzg");
```

The native modules in the project distribution are `http.dll` for Windows and `http.so` for Linux. Make sure the wrapper and native module are available to your BSL environment. See [README.md](README.md) for native build information.

## Getting Started

Create a server, define a request callback, and start accepting connections:

```javascript
include("lib/http.bzg");

var server = http(8080);

server.get = function(path, request) {
    if (path == "/") {
        server.sendResponse("Hello from BSL!", "text/plain", 200);
    } else {
        server.sendResponse("Not found", "text/plain", 404);
    }
};

print("Listening on http://localhost:8080");
server.run();
```

Open `http://localhost:8080/` in a browser. `run()` normally continues accepting connections and does not return.

## Examples

### Query Parameters and POST Forms

```javascript
include("lib/http.bzg");

var server = http(8080);

server.get = function(path, request) {
    var name = server.getQuery("name");
    if (name == null) {
        server.sendResponse("Supply ?name=your-name", "text/plain", 200);
    } else {
        server.sendResponse("Hello, " + name, "text/plain", 200);
    }
};

server.post = function(path, request) {
    var name = server.getPost("name");
    if (name == null) {
        server.sendResponse("Missing name", "text/plain", 400);
    } else {
        server.sendResponse("Received: " + name, "text/plain", 200);
    }
};

server.run();
```

`getPost()` reads URL-encoded form fields. Use `savePostFile()` for multipart file uploads.

### HTTPS Server

```javascript
include("lib/http.bzg");

var server = http(8443);
server.allowLocalOnly();

server.get = function(path, request) {
    server.sendResponse("Secure server", "text/plain", 200);
};

if (server.enableTLS("cert.pem", "key.pem") == -1) {
    print("TLS setup failed; server not started.");
} else {
    print("Listening on https://localhost:8443");
    server.run();
}
```

Use a certificate trusted by the client and valid for the server hostname. Call `enableTLS()` before `run()`; do not start the server if TLS setup fails.

### HTTP Client

```javascript
include("lib/http.bzg");

var client = http();
var response = client.requestGET(
    "https://example.com/",
    "Accept: text/html\r\n"
);

if (response == null) {
    print("Request failed");
} else {
    print(response);
    print(client.getResponseBody(response));
}
```

Client methods return the raw response, including the status line and headers. Check the status before treating the body as a successful result.

### WebSocket Echo

```javascript
include("lib/http.bzg");

var server = http(8080);

server.get = function(path, request) {
    server.sendResponse("WebSocket server", "text/plain", 200);
};

server.onConnect = function(clientId, path) {
    server.send(clientId, "Connected");
};

server.onData = function(message, clientId) {
    server.send(clientId, "Echo: " + message);
};

server.onDisconnect = function(clientId) {
    print("Disconnected: " + clientId);
};

server.run();
```

Connect a WebSocket client to `ws://localhost:8080/`. With TLS enabled, use `wss://` instead.

### Server-Sent Events

```javascript
include("lib/http.bzg");

var server = http(8080);

server.sse("/events", function(clientId) {
    server.sendSSE(clientId, "ready", "Connected");
});

server.get = function(path, request) {
    if (path == "/publish") {
        var count = server.sendSSEAll("update", "New update");
        server.sendResponse("Sent to " + count + " clients", "text/plain", 200);
    } else {
        server.sendResponse("Connect to /events", "text/plain", 200);
    }
};

server.run();
```

### File Upload and Download

```javascript
include("lib/http.bzg");

var server = http(8080);

server.get = function(path, request) {
    if (path == "/download") {
        server.sendFile("public/report.pdf");
    } else {
        server.sendResponse("Not found", "text/plain", 404);
    }
};

server.post = function(path, request) {
    if (path == "/upload") {
        var bytes = server.savePostFile("upload", "uploads/incoming.bin");
        if (bytes > 0) {
            server.sendResponse("Upload saved", "text/plain", 200);
        } else {
            server.sendResponse("Upload failed", "text/plain", 400);
        }
    } else {
        server.sendResponse("Not found", "text/plain", 404);
    }
};

server.run();
```

The upload directory must exist and be writable. Choose server-side paths yourself rather than using untrusted paths from requests. Apply appropriate file size and type restrictions.

### OAuth 2

The [oauth.bzg](oauth.bzg) example demonstrates Google and GitHub authorization-code login. Configure the provider credentials and redirect URIs in a private `oauth_config.bzg`, configure HTTPS, and use `include("lib/http.bzg");` to load the library.

The application starts authorization with `oauthStart()`, checks the callback with `oauthValidateState()`, exchanges the code with `oauthExchangeCode()`, and validates the provider response before creating a session. Never commit client secrets.

## API Reference

### Constructor

```javascript
var server = http(port, maxKeepAlive, maxWebSocket, maxSSE, workers);
```

All arguments are optional and must be integers:

| Argument | Default | Range | Description |
| :--- | :--- | :--- | :--- |
| `port` | `80` | 1–65535 | Server port. |
| `maxKeepAlive` | `128` | 0–32768 | Maximum keep-alive connections. |
| `maxWebSocket` | `128` | 0–8192 | Maximum WebSocket clients. |
| `maxSSE` | `128` | 0–4096 | Maximum SSE clients. |
| `workers` | `4` | 1–256 | Number of request workers. |

A zero client limit disables that connection type. `http()` returns an object, `-1` for invalid configuration or initialization failure, or `null` if method allocation fails. One server configuration is supported per process; later `http()` calls must use the same settings.

### Server and Request Methods

| Method | Description |
| :--- | :--- |
| `run()` | Start the server; normally does not return. Returns `-1` on startup failure. |
| `allowLocalOnly()` | Bind to IPv4 loopback instead of accepting remote TCP connections. |
| `allowIP(address)` | Add a numeric IPv4 address to the TCP connection allowlist. Returns `-1` on error. |
| `enableTLS(certPath, keyPath[, password])` | Enable HTTPS and WSS with a PEM certificate and private key. Returns `null` on success or `-1` on failure. |
| `sendResponse(body, mimeType[, status])` | Send a response; the default status is `200`. |
| `sendFile(path)` | Send a file from the server filesystem. |
| `redirect(location)` | Send a `302` redirect. |
| `addHeader(line)` | Add a response header before sending the response. |
| `getQuery(name)` | Get a URL-decoded query value, or `null` if missing or empty. |
| `getPost(name)` | Get a URL-encoded POST form value, or `null` if not found. |
| `getHeader(name)` | Get a request header, or `null` if not found. Header names are case-insensitive. |
| `getCookie(name)` | Get a URL-decoded cookie value, or `null` if missing or empty. |
| `getClientIP()` | Get the current connection's numeric peer address, or `null` on failure. |
| `setCookie(value)` | Set the `session_user` cookie and redirect to `/`. |
| `logoutUser()` | Clear the `session_user` cookie and redirect to `/`. |
| `savePostFile(path)` | Save an uploaded file to a fixed path; returns bytes saved or `0` on failure. |
| `savePostFile(fieldName, path)` | Save the named multipart file field; returns bytes saved or `0` on failure. |

Request and response methods operate on the request currently being handled. Send one response per request; if no response is sent, the server sends a `404`.

### HTTP Client and Helpers

| Method | Description |
| :--- | :--- |
| `requestGET(url[, headers])` | Send a GET request. |
| `requestPOST(url[, headers[, body]])` | Send a POST request. |
| `request(url, method[, headers[, body]])` | Send a request using the specified method. |
| `urlEncode(text)` | URL-encode text. |
| `getResponseBody(response)` | Return the text following the response headers. |

Request methods return the raw HTTP response string or `null` on failure. Separate custom header lines with `\r\n`. Outbound HTTPS verifies the certificate chain and hostname.

### WebSocket and SSE Methods

| Method | Description |
| :--- | :--- |
| `send(clientId, text)` | Send a WebSocket text message to one client; returns `1` or `0`. |
| `sendAll(text)` | Broadcast a WebSocket text message; returns the number of clients sent to. |
| `close(clientId)` | Close a WebSocket client; returns `1` or `0`. |
| `sse(path, callback)` | Register an SSE endpoint and its connection callback. |
| `sendSSE(clientId, data)` | Send an SSE data event; returns `1` or `0`. |
| `sendSSE(clientId, event, data)` | Send a named SSE event; returns `1` or `0`. |
| `sendSSEAll(data)` | Broadcast an SSE data event; returns the number of clients sent to. |
| `sendSSEAll(event, data)` | Broadcast a named SSE event; returns the number of clients sent to. |
| `closeSSE(clientId)` | Close an SSE connection; returns `1` or `0`. |

Invalid WebSocket method arguments can return `null`. Registering an existing SSE path replaces its callback. Avoid untrusted line breaks in SSE event names and data.

### OAuth and Sessions

| Method | Description |
| :--- | :--- |
| `generateSessionToken()` | Generate a random 256-bit token as 64 hexadecimal characters, or `null` on failure. |
| `oauthStart(url, clientId, redirectUri, scope[, extraParams])` | Set a state cookie and redirect to the HTTPS authorization endpoint; returns `1` or `0`. |
| `oauthValidateState()` | Validate the returned state against the cookie; returns `1` or `0`. |
| `oauthExchangeCode(url, clientId, clientSecret, redirectUri, code)` | Exchange a code using HTTPS; returns the raw response or `null`. |
| `oauthGetAccessToken(json)` | Extract `access_token` from a JSON response, or return `null`. |
| `oauthGetError(json)` | Extract OAuth error details from a JSON response, or return `null`. |
| `oauthSessionCreate(profileJson)` | Store a profile and return a session ID, or `null` on failure. |
| `oauthSessionGet()` | Return the profile for the `bsl_session` cookie, or `null`. |
| `oauthSessionClear()` | Clear the session identified by the `bsl_session` cookie; returns `1` or `0`. |

The in-memory session store accepts profiles with a non-empty `sub` or `login` string, holds up to 1,024 sessions, and expires them after one hour. Sessions are lost on restart. Creating a session does not set a cookie; the application must set `bsl_session` itself. The token generator does not create or store a session.

## Callbacks

Set callbacks before calling `run()`. BSL callbacks are serialized by the interpreter.

| Callback | Parameters | Description |
| :--- | :--- | :--- |
| `server.get` | `path`, `request` | Handles a GET request. |
| `server.post` | `path`, `request` | Handles a POST request. |
| `server.onConnect` | `clientId`, `path` | Called after a WebSocket handshake. |
| `server.onData` | `message`, `clientId` | Called when a WebSocket text message arrives. |
| `server.onDisconnect` | `clientId` | Called when a WebSocket client disconnects. |
| `sse(path, callback)` | `clientId` | Calls the registered function when an SSE client connects. |

For HTTP callbacks, `path` excludes the query string and `request` is the raw request. In `onConnect`, request headers refer to the WebSocket upgrade request, not a separate page request.

## Protocol and Security Notes

- Without TLS the server uses HTTP and WS. With TLS it uses HTTPS and WSS and negotiates HTTP/2 or HTTP/1.1 over TCP.
- HTTP/3 over QUIC requires a compatible OpenSSL build with QUIC support (OpenSSL 3.5 or later) and a working UDP listener. If it cannot start, the TCP server remains available.
- SSE is not supported over HTTP/2 or HTTP/3; those streams are reset so clients can fall back to HTTP/1.1.
- `allowIP()` entries are additive and apply to TCP peer addresses, not forwarded headers. `allowLocalOnly()` restricts the TCP listener to IPv4 loopback. Account separately for the UDP listener when enabling HTTP/3.
- Cookies and request values are client-controlled. Do not treat them as authenticated identity without server-side validation. Use secure cookie attributes and HTTPS for sessions.
- OAuth helpers do not perform complete OpenID Connect identity-token validation or provide PKCE. Validate provider data and use a complete OAuth/OIDC implementation where required. The state cookie supports one in-flight login per browser.
- Do not pass an untrusted request path directly to `sendFile()` or use untrusted upload paths.

## License and Author

- **License:** [MIT](../LICENSE)
- **Author:** Jofel Batutay ([Bonezegei](https://github.com/bonezegei))
- **Website:** [bonezegei.com](https://bonezegei.com)
