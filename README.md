# Postwave

A minimal, fast API client for developers. Inspect, build, and fire HTTP requests — available as a native desktop app and a web app.


---

## What is Postwave?

Postwave is a Postman alternative built for developers who want a focused, lightweight tool without the bloat. It runs natively on macOS via Tauri and also works in the browser via GitHub Pages.

---

## Features

### Request Builder

The core of Postwave. Build any HTTP request from a clean URL bar.

- **7 HTTP methods** — GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, each colour-coded
- **URL bar** — type or paste any endpoint; supports `{{variable}}` substitution inline
- **Press Enter** to send — no need to reach for the mouse
- **Send button** with a loading spinner while the request is in flight

### Query Parameters

Add query parameters as key-value pairs without manually editing the URL.

- Toggle individual params on/off without deleting them
- Active param count shown on the tab badge
- Changes reflect in the URL in real time

### Headers

Full control over request headers.

- Add any custom header (e.g. `Content-Type`, `Accept`, `X-API-Key`)
- Toggle headers on/off per row
- Active header count shown on the tab badge

### Request Body

Three body modes for different API types:

| Mode | Description |
|---|---|
| **JSON** | Syntax-highlighted editor with a Format button to auto-prettify |
| **Form Data** | Key-value table that sends as `multipart/form-data` |
| **Raw** | Plain text body with configurable Content-Type |

### Authentication

Built-in auth configuration — no need to manually set Authorization headers:

| Type | Details |
|---|---|
| **Bearer Token** | Injects `Authorization: Bearer <token>` |
| **Basic Auth** | Base64-encodes `username:password` automatically |
| **API Key** | Inject into a named header or as a query param |

### Environment Variables

Define variables once, use them everywhere.

```
base_url  =  https://api.example.com
token     =  my-secret-token
api_ver   =  v2
```

Reference with `{{variable_name}}` in the URL, headers, params, or body:

```
URL:     {{base_url}}/{{api_ver}}/users
Header:  Authorization: Bearer {{token}}
Body:    { "host": "{{base_url}}" }
```

- Create multiple environments (Production, Staging, Local)
- Switch active environment from the topbar badge
- Variables are resolved at send time

### Collections

Organise saved requests into named collections.

- Save any request to a collection with a custom name
- Rename and delete collections
- Click any saved request to open it in a new tab
- Nested structure — one collection, many requests

### Multi-Tab Interface

Work on multiple requests at the same time.

- Open any number of tabs simultaneously
- Each tab has fully independent state (URL, headers, body, response)
- Add tabs with `+`, close with `×`
- Tabs persist across sessions

### Response Viewer

Three views for inspecting the response:

| View | Description |
|---|---|
| **Pretty** | Collapsible, colour-coded JSON tree — expand and collapse nodes |
| **Raw** | Full response body as plain text |
| **Headers** | All response headers in a clean table |

Status bar always shows:
- **Status code** with colour (green 2xx, yellow 3xx, red 4xx/5xx)
- **Response time** in milliseconds
- **Response size** in bytes / KB

One-click **Copy** button to copy the full response body.

### Request History

Every request you send is logged automatically.

- Last **100 requests** stored with method, URL, status code, and timestamp
- Click any history entry to reopen it in a new tab
- Persists across sessions

### cURL Export

Generate a ready-to-paste cURL command for any request.

- Click **cURL** in the URL bar to reveal the command
- Includes method, URL, all active headers, auth, and body
- One-click **Copy** to clipboard

### Import / Export

Share and back up your collections as JSON files.

- **↓ Export** — downloads all collections as `postwave-collections.json`
- **↑ Import** — loads a previously exported file back into the app

```json
{
  "version": 1,
  "collections": [ ... ]
}
```

### Dark / Light Mode

Toggle between dark and light themes from the topbar.

- Dark mode by default — easy on the eyes for long sessions
- Light mode for bright environments
- Preference persisted across sessions

### Persistence

Everything is saved automatically.

- All tabs, collections, environments, and history survive a refresh or app restart
- No account required, no cloud sync — all stored locally in `localStorage`

---


## Credits

Developed by **Kowsik Nalluri**

Built with React · TypeScript · Vite · Tauri · Rust
