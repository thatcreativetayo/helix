# Helix architecture

Helix exposes a developer's local HTTP service through a public relay. The repository separates the local CLI client from the internet-facing relay and web application.

## Components

```mermaid
flowchart LR
  B["Public browser / webhook"] -->|HTTPS request| R["Relay server"]
  R <-->|Persistent WebSocket| C["Helix CLI"]
  C -->|Local HTTP request| L["Developer service on localhost"]
  R --> DB[("Appwrite")]
  C --> AUTH["Radon session"]
  R --> AUTH
  DASH["Web dashboard"] --> R
```

## Request lifecycle

```mermaid
sequenceDiagram
  participant U as Public caller
  participant R as Relay
  participant C as CLI
  participant L as Local service
  U->>R: HTTP request to public tunnel URL
  R->>C: Forward request over tunnel socket
  C->>L: Proxy request to localhost port
  L-->>C: Local response
  C-->>R: Response over WebSocket
  R-->>U: HTTP response
```

1. The CLI authenticates and opens a persistent WebSocket connection to the relay.
2. The client registers a tunnel name and local port.
3. The relay maps the public tunnel path to the connected client.
4. Incoming HTTP requests are sent through the socket to the CLI.
5. The CLI proxies each request to the configured local server and returns the response.
6. The relay returns the proxied response to the public caller.

## Repository responsibilities

- **client/** — CLI commands, local configuration/session handling, WebSocket connection, and local HTTP proxying.
- **relay/** — Public HTTP entry point, WebSocket tunnel coordination, authentication, tunnel routing, and persistence.
- **app/** — Browser dashboard for account and tunnel management.

## Data and identity

The documented deployment uses Appwrite for application/tunnel data and Radon with PostgreSQL for authentication storage. The CLI and relay need compatible auth configuration. Keep API keys and signing secrets server-side; do not expose relay credentials in the dashboard bundle.

## Local development

Follow the root README for the current setup sequence and environment variable names. Run the relay, dashboard, and CLI as separate processes. A successful CLI build alone does not verify public routing: test the complete request path through the relay to a local HTTP service.

## Operational considerations

- The tunnel depends on a live client connection; reconnect behavior and heartbeats determine whether a tunnel is available.
- Public tunnel URLs expose the configured local service. Do not tunnel services that are not intended to be reachable by external callers.
- Path rewriting is relevant when proxied HTML contains relative asset URLs.
- Billing and account state are separate from the data path that forwards HTTP traffic.
