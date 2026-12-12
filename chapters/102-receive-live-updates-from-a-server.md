| [Previous: Run Heavy Tasks with Web Workers](101-run-heavy-tasks-with-web-workers.md) | [Next: Explore and Update the DOM Tree](103-explore-and-update-the-dom-tree.md) |
| --- | ---: |

# 102 - Receive Live Updates from a Server

**Main idea:** Use Server-Sent Events to keep an HTTP connection open so a server can send new updates to a web page.

**Prerequisites:** Chapters 001 to 101

## What Server-Sent Events do

Server-Sent Events, often shortened to SSE, let a server send text updates to a page over a long-lived HTTP connection. The page starts the connection with JavaScript. The server can then send an update whenever it has new information, without waiting for the page to repeatedly ask for it.

SSE is one-way. Data flows from the server to the page. If the page needs to send a message back, use a separate request such as `fetch()` or a form submission.

```text
Page opens a connection  -------------------->  Server
Page receives update    <--------------------  Server sends event
Page receives another   <--------------------  Server sends event
```

Examples include a live activity feed, build status, delivery progress, and public announcements. SSE does not replace a database or guarantee that a visitor will receive every update while offline.

## Compare SSE with polling and WebSockets

With polling, a page asks the server for updates again and again. This can work for simple cases, but it makes requests even when nothing changed. SSE keeps one connection open for server-to-page messages.

| Option | Direction | Common use |
| --- | --- | --- |
| Polling with `fetch()` | Page asks, server answers | Occasional checks or a simple fallback |
| Server-Sent Events | Server sends updates to page | Live status and feeds |
| WebSocket | Page and server send messages both ways | Interactive two-way live communication |

Choose the simplest option that fits the communication. If the page only needs to receive updates, SSE may fit. If both sides need to exchange frequent messages over one connection, consider WebSockets.

## Know the parts of an SSE connection

The browser provides the `EventSource` interface. The page constructs an `EventSource` with a URL, listens for events, and closes it when it no longer needs updates. The server must respond with the `text/event-stream` content type and send events in the SSE text format.

```text
HTML page and JavaScript
  | new EventSource("/events")
  v
HTTP server keeps response open
  | Content-Type: text/event-stream
  | data: a message
  | blank line ends the event
  v
Browser fires a message event
```

The JavaScript API alone is not enough. A static HTML file cannot create a live event stream by itself. You need a server endpoint that keeps the response open and writes events as they become available.

## Listen for a basic message

Create an `EventSource` and handle its `message` event. The `data` property contains the text sent by the server.

```html
<p id="connection-status">Connecting...</p>
<ul id="updates"></ul>
<script src="main.js"></script>
```

```js
// main.js
const connectionStatus = document.querySelector("#connection-status");
const updates = document.querySelector("#updates");

if ("EventSource" in window) {
    const stream = new EventSource("/events");

    stream.addEventListener("open", () => {
        connectionStatus.textContent = "Connected. Waiting for updates.";
    });

    stream.addEventListener("message", (event) => {
        const item = document.createElement("li");
        item.textContent = event.data;
        updates.prepend(item);
    });

    stream.addEventListener("error", () => {
        connectionStatus.textContent = "Connection interrupted. Reconnecting if possible.";
    });
} else {
    connectionStatus.textContent = "This browser does not support EventSource.";
}
```

The `open` event means the connection has opened. The default `message` event is used for events that do not have a custom event name. Set `textContent` when displaying plain text so a message is not interpreted as HTML.

## Send correctly formatted events from a server

An event stream is UTF-8 text. Each event is a group of field lines followed by a blank line. The server sends the response header `Content-Type: text/event-stream` and should avoid buffering the stream so updates can reach the browser promptly.

```text
Content-Type: text/event-stream

data: The service is ready.

data: A second update arrived.

```

The blank line after each message ends that event. Without it, the browser may continue treating later lines as part of the same unfinished message.

## Build a small Node.js event endpoint

The following example uses Node.js built-in HTTP tools. Save it as `server.js` and run it with Node. This small backend only handles the `/events` route, so serve your page with a web server and route its `/events` request to this backend. A development server proxy can do this. If the page instead connects directly from a different port, configure CORS on the backend for the page's origin. The endpoint writes a numbered update every two seconds and stops its timer when the client disconnects.

```js
import { createServer } from "node:http";

const server = createServer((request, response) => {
    if (request.url !== "/events") {
        response.writeHead(404, { "Content-Type": "text/plain" });
        response.end("Event endpoint not found.");
        return;
    }

    response.writeHead(200, {
        "Content-Type": "text/event-stream; charset=utf-8",
        "Cache-Control": "no-cache",
        "Connection": "keep-alive",
    });

    response.write("retry: 3000\n\n");

    let number = 0;
    const timer = setInterval(() => {
        number += 1;
        const update = {
            number,
            message: `Update ${number} from the server`,
            sentAt: new Date().toISOString(),
        };

        response.write(`data: ${JSON.stringify(update)}\n\n`);
    }, 2000);

    response.on("close", () => {
        clearInterval(timer);
    });
});

server.listen(3000, () => {
    console.log("Event server listening at http://localhost:3000");
});
```

This server file uses JavaScript modules. In a small practice folder, enable Node.js module syntax in `package.json` with `"type": "module"`, or rewrite the imports using Node.js CommonJS syntax. Run `node server.js` in the terminal.

If the page is served from another port, it has a different origin. Configure the server's Cross-Origin Resource Sharing rules for that page origin, or serve the page and endpoint from the same origin. Do not add a wildcard origin when credentials are enabled.

## Read JSON updates

An event's data is text, even when it contains JSON. Convert it with `JSON.parse()` inside a `try` block so invalid data does not break the page's event handler.

```js
stream.addEventListener("message", (event) => {
    try {
        const update = JSON.parse(event.data);
        const item = document.createElement("li");
        item.textContent = `${update.message} at ${update.sentAt}`;
        updates.prepend(item);
    } catch (error) {
        console.error("The server sent an unreadable update.", error);
    }
});
```

The server example sends one JSON object per event. If the server instead sends ordinary text, do not call `JSON.parse()` on it.

## Listen for named events

The server can include an `event` field to name a message. Listen for that name with `addEventListener()`.

```text
event: delivery-update
data: {"stage":"On the way","percent":65}

```

```js
stream.addEventListener("delivery-update", (event) => {
    const update = JSON.parse(event.data);
    document.querySelector("#delivery-stage").textContent =
        `${update.stage} - ${update.percent}%`;
});
```

Named event listeners do not replace the regular `message` listener. Use names when different update types should have different handlers, such as `notice`, `progress`, or `delivery-update`.

## Understand the event stream fields

An event can contain several fields. The blank line ends the event.

```text
id: update-42
event: status
retry: 5000
data: {"state":"ready"}

```

| Field | Purpose |
| --- | --- |
| `data` | Carries the event's text data |
| `event` | Gives the event a name for a custom listener |
| `id` | Gives the event an identifier that can help with reconnection |
| `retry` | Sets a reconnection delay in milliseconds when its value is an integer |

An event may have multiple `data:` lines. The browser joins them with newline characters. A line that begins with a colon is a comment and does not create a message. Servers sometimes send comments as keep-alive activity when updates are rare.

## Handle reconnection and errors

When a connection drops temporarily, the browser normally tries to reconnect. The server can send a `retry:` field with a number of milliseconds to suggest how long the browser waits before reconnecting. Listen for `error` to update the page's connection status, but do not assume every error means the connection is permanently closed.

```js
stream.addEventListener("error", () => {
    if (stream.readyState === EventSource.CONNECTING) {
        connectionStatus.textContent = "Connection lost. Trying again...";
    } else if (stream.readyState === EventSource.CLOSED) {
        connectionStatus.textContent = "The event connection is closed.";
    }
});
```

The `readyState` values are `CONNECTING`, `OPEN`, and `CLOSED`. Automatic reconnection does not by itself guarantee that the page receives every message sent while it was disconnected. Reliable replay needs server-side event IDs and server logic that can resume from the last event received.

## Close the connection when finished

An event stream stays open, so close it when the visitor no longer needs it, such as when leaving a live view or pressing a Stop button. Calling `close()` stops this `EventSource` from reconnecting.

```html
<button id="stop-updates" type="button">Stop updates</button>
```

```js
document.querySelector("#stop-updates").addEventListener("click", () => {
    stream.close();
    connectionStatus.textContent = "Live updates stopped.";
});
```

The server should also notice when the client disconnects and release any timers or other resources it created for that connection.

## Send information back to the server

`EventSource` is for receiving events. It does not provide a method to send a message to the server. Use a separate HTTP request when the visitor needs to change something.

```js
async function markNoticeAsRead(noticeId) {
    const response = await fetch("/notices/read", {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
        },
        body: JSON.stringify({ noticeId }),
    });

    if (!response.ok) {
        throw new Error("The notice could not be updated.");
    }
}
```

Use `fetch()` for the page-to-server action and keep the `EventSource` for server-to-page updates. If both directions need to use one live connection, SSE is not the right fit by itself.

## Consider origins and access

An event URL follows the same-origin rules used by browser requests. For a different origin, the server must return the appropriate CORS headers. The `EventSource` constructor accepts a URL and an optional credentials setting, but it does not let the page add arbitrary request headers.

```js
const stream = new EventSource("https://updates.example.test/events", {
    withCredentials: true,
});
```

Use a trusted URL, configure access on the server, and do not put passwords or long-lived secrets in a URL. When credentials are enabled across origins, the server must allow the specific requesting origin and credentials. Follow your application's authentication and authorization rules for every event connection.

## Choose SSE for the right job

SSE can fit dashboards, public feeds, progress updates, and notices where the server needs to send information to a page. It is not a replacement for normal page requests, storage, or two-way messaging.

```text
Use SSE: a build page receives new build status from a server
Use fetch: a visitor presses a button to start a build
Use WebSocket: a visitor and server exchange live chat messages
```

Avoid opening more connections than needed. A page should close streams it no longer uses, and production servers should be configured to support long-lived responses without buffering or timing out useful connections.

## Common mistakes

- Expecting `EventSource` to send data from the page to the server.
- Forgetting that a server endpoint is required.
- Using the wrong response content type instead of `text/event-stream`.
- Forgetting the blank line that ends each event.
- Treating `event.data` as an object without parsing JSON text.
- Calling `JSON.parse()` without handling invalid data.
- Trying to handle a named event with only the default `message` listener.
- Assuming an `error` event always means the browser stopped reconnecting.
- Forgetting to call `close()` when live updates are no longer needed.
- Assuming automatic reconnection replays every missed update.
- Ignoring CORS when the page and event endpoint have different origins.
- Sending untrusted event text to the page with `innerHTML`.

## Exercises

1. What does SSE allow a server to do?
2. In which direction does an SSE event stream send information?
3. What JavaScript interface creates a browser connection to an event stream?
4. What content type should an SSE server return?
5. What line ending marks the end of an event message?
6. Which property on a message event contains the server's text?
7. Why does a page use `JSON.parse()` for JSON event data?
8. What is the difference between a default `message` event and a named event?
9. Which method listens for an event with a custom name?
10. What does the `data` field carry?
11. What is the purpose of the `id` field?
12. What does the `retry` field suggest to the browser?
13. What happens when a connection drops temporarily?
14. Does automatic reconnection alone guarantee that no update is missed?
15. What method closes an `EventSource` connection?
16. How can a page send an action back to the server while using SSE for updates?
17. Why might a server send a line beginning with a colon?
18. What should the page do when JSON event data is malformed?
19. What must a server configure if the event endpoint has a different origin from the page?
20. When might WebSockets be a better choice than SSE?

## Coding challenges

### Challenge 1 - Build a live notice list

Create a page that connects to an event endpoint and adds each default message to a list. Show the connection status, keep the newest notice at the top, and insert message text safely.

### Challenge 2 - Display structured delivery updates

Make the server send a named `delivery-update` event containing JSON with a stage and percentage. Listen for that event, parse the data safely, and update a progress message in the page.

### Challenge 3 - Show connection state

Create a connection status area that responds to `open` and `error` events. Use `readyState` to distinguish a reconnecting stream from a closed stream, and avoid displaying a success message before the connection opens.

### Challenge 4 - Add a stop and restart control

Add Stop and Start buttons. Stop should close the current stream and prevent its automatic reconnection. Start should create a new stream only when one is not already active.

### Challenge 5 - Resume a numbered activity feed

Create a server that assigns an increasing `id` to each event. Design a reconnect strategy that can use the last event ID to send missed entries again. Explain what the server must store and why EventSource alone cannot replay data the server no longer has.

## Quick review

- SSE keeps an HTTP response open so a server can send updates to a page.
- Use `EventSource` in the page and a `text/event-stream` endpoint on the server.
- Each event is text fields followed by a blank line.
- Use `message` for unnamed events and `addEventListener()` for named events.
- Reconnection is automatic in many temporary disconnects, but replay depends on server logic.
- Use `close()` when updates are no longer needed.
- Use a separate request for page-to-server actions.

| [Previous: Run Heavy Tasks with Web Workers](101-run-heavy-tasks-with-web-workers.md) | [Next: Explore and Update the DOM Tree](103-explore-and-update-the-dom-tree.md) |
| --- | ---: |

## References

- [Server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
