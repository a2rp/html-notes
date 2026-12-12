| [Previous: Save Small Preferences with Web Storage](100-save-small-preferences-with-web-storage.md) | [Next: Receive Live Updates from a Server](102-receive-live-updates-from-a-server.md) |
| --- | ---: |

# 101 - Run Heavy Tasks with Web Workers

**Main idea:** Move suitable JavaScript calculations into a worker so the page can keep responding to the visitor.

**Prerequisites:** Chapters 001 to 100

## Why a page may feel stuck

The browser runs normal page JavaScript on the main thread. That thread also handles many page tasks, including user input and updates to the screen. A long calculation on the main thread can make buttons feel slow and prevent the page from repainting until the calculation finishes.

A Web Worker runs JavaScript in a separate background thread. The page and worker exchange messages. A worker is useful for a calculation that takes enough time to affect the interface, but it adds setup and message-passing overhead. Small, quick tasks usually belong on the main thread.

```text
Page and main thread                 Worker thread
---------------------                -------------
Send input with postMessage()  ---->  Calculate in the background
Receive a message              <----  Send a result with postMessage()
Update the page
```

## Understand the worker boundary

A worker does not have the page's `window` or direct access to its DOM. It cannot call `document.querySelector()` to change a heading. Instead, the worker sends a result to the page, and the page updates the DOM.

Both sides use `postMessage()` to send data and a `message` event to receive it. Message data is structured-cloned, so pass data such as numbers, strings, arrays, and plain objects. Functions and DOM elements are not ordinary message values.

```js
// In the page script
worker.postMessage({ action: "sum", numbers: [4, 7, 9] });

worker.addEventListener("message", (event) => {
    console.log(event.data);
});
```

```js
// In the worker script
self.addEventListener("message", (event) => {
    const total = event.data.numbers.reduce((sum, number) => sum + number, 0);
    self.postMessage({ total });
});
```

The worker's global scope is `self`. Do not use `window` or page DOM methods inside a worker.

## Create the smallest working worker

Keep the page file and worker file separate. For example, a folder can contain:

```text
worker-demo/
  index.html
  main.js
  sum-worker.js
```

The page can contain a place to show a result and load the main script:

```html
<p id="result">Waiting for a calculation.</p>
<script src="main.js"></script>
```

Create a worker from the page script and send it a message:

```js
const result = document.querySelector("#result");

if ("Worker" in window) {
    const worker = new Worker("sum-worker.js");

    worker.addEventListener("message", (event) => {
        result.textContent = `The total is ${event.data}`;
    });

    worker.postMessage({ start: 1, end: 100000 });
} else {
    result.textContent = "This browser does not support Web Workers.";
}
```

The worker receives the range, calculates the sum, and sends the result back:

```js
self.addEventListener("message", (event) => {
    const { start, end } = event.data;
    let total = 0;

    for (let number = start; number <= end; number += 1) {
        total += number;
    }

    self.postMessage(total);
});
```

The exact file path is resolved relative to the page that creates the worker. Check the browser console and Network panel if the worker file cannot be found.

## Run the example through a local server

Open the page through a local development server, such as the server already used for your project. Do not rely on opening the HTML file directly with a `file://` URL. Browsers can restrict worker loading from local files because of origin and security rules.

In a simple HTML project, start the local server from the project folder, then open the local address it provides. Keep `index.html`, `main.js`, and `sum-worker.js` at the paths used in the example.

## Send input and get a result

The page and worker can exchange several messages during the worker's lifetime. Give messages a clear shape so the page and worker agree on what each message means.

```js
// main.js
const worker = new Worker("sum-worker.js");

worker.addEventListener("message", (event) => {
    const { type, value } = event.data;

    if (type === "complete") {
        document.querySelector("#result").textContent = `Total: ${value}`;
    }
});

worker.postMessage({ type: "sum", start: 1, end: 100000 });
```

```js
// sum-worker.js
self.addEventListener("message", (event) => {
    const message = event.data;

    if (message.type !== "sum") {
        return;
    }

    let total = 0;
    for (let value = message.start; value <= message.end; value += 1) {
        total += value;
    }

    self.postMessage({ type: "complete", value: total });
});
```

Named message types are helpful when a worker handles more than one kind of request. The page can also send another message after the first calculation finishes.

## Validate worker input

Messages can come from bugs in your own page code. Check their shape and limits before using them. This worker accepts only safe integer ranges and rejects very large ranges.

```js
self.addEventListener("message", (event) => {
    const { start, end } = event.data ?? {};
    const validRange =
        Number.isSafeInteger(start) &&
        Number.isSafeInteger(end) &&
        end >= start &&
        end - start <= 1_000_000;

    if (!validRange) {
        self.postMessage({ type: "error", message: "Choose a valid range." });
        return;
    }

    let total = 0;
    for (let value = start; value <= end; value += 1) {
        total += value;
    }

    self.postMessage({ type: "complete", total });
});
```

Validation prevents an unexpected message from asking the worker to perform an unbounded calculation. In a real application, choose limits that fit the task.

## Show progress messages

A worker can send progress updates as well as a final result. The page can display those updates without giving the worker access to the DOM.

```js
// progress-worker.js
self.addEventListener("message", (event) => {
    const { items } = event.data;
    let processed = 0;

    for (const item of items) {
        // Replace this line with a useful calculation for each item.
        processed += item;

        if (processed % 1000 === 0) {
            self.postMessage({ type: "progress", processed });
        }
    }

    self.postMessage({ type: "complete", processed });
});
```

```js
// main.js
worker.addEventListener("message", (event) => {
    if (event.data.type === "progress") {
        status.textContent = `Working... ${event.data.processed} processed`;
    }

    if (event.data.type === "complete") {
        status.textContent = `Finished: ${event.data.processed}`;
    }
});
```

For long-running work, design the worker to report useful progress at sensible intervals. Sending a message for every tiny operation creates unnecessary overhead.

## Handle worker errors

Listen for an error on the worker object in the page. A worker can also send an application-level error message when it detects invalid input or a task it cannot complete.

```js
worker.addEventListener("error", (event) => {
    status.textContent = "The background task failed.";
    console.error(event.message, event.filename, event.lineno);
});

worker.addEventListener("messageerror", () => {
    status.textContent = "The result could not be read.";
});
```

Keep user-facing messages understandable. Use the console for debugging details instead of showing internal file paths or stack traces to visitors.

## Stop a worker

Call `terminate()` on the page's worker object to stop it immediately. The worker cannot finish its current task or clean up after termination, so use this when the visitor cancels or when the worker is no longer needed.

```js
const worker = new Worker("sum-worker.js");

cancelButton.addEventListener("click", () => {
    worker.terminate();
    status.textContent = "Calculation cancelled.";
});
```

A worker can also close itself by calling `self.close()` after it has completed its own cleanup. A terminated worker cannot be reused. Create a new `Worker` if another task needs to run.

## Use a module worker

Module workers can use JavaScript module imports. Set the worker type when constructing it:

```js
const worker = new Worker("./workers/report-worker.js", {
    type: "module",
});
```

Then the worker can import a helper module:

```js
// workers/report-worker.js
import { calculateReport } from "./report-tools.js";

self.addEventListener("message", (event) => {
    const report = calculateReport(event.data);
    self.postMessage(report);
});
```

Use a module worker when imports help organize the code. A classic worker can use `importScripts()` for compatible scripts, but do not mix that approach with module import syntax.

## Know what belongs in a worker

Workers are best for work that can happen independently of the page's DOM, such as processing a large data set, parsing a file, filtering records, or calculating a report. They can also make network requests with APIs such as `fetch()`.

Keep direct page updates, button handling, and short calculations in the page script. A worker has startup and message costs, so moving every small function into a worker can make the application harder to understand without making it faster.

```text
Good worker task: calculate summary statistics for a large data set
Page task: read a button click and update a heading
Poor worker task: add two values instantly, then pay worker startup cost
```

## Common mistakes

- Trying to use `document` or `window` inside a worker.
- Forgetting to handle the worker's `message` event in the page.
- Sending a message with a different property name than the worker expects.
- Assuming a worker can update the page by itself.
- Opening the page with `file://` and assuming worker loading will work.
- Creating a worker for a calculation that is already quick.
- Sending too many progress messages.
- Passing functions or DOM elements as message data.
- Forgetting to handle worker errors.
- Calling `terminate()` and expecting the same worker to run again.
- Allowing a message to request an unlimited amount of work.
- Forgetting that the worker script path is relative to the page URL.

## Exercises

1. What problem can a long calculation on the main thread cause?
2. What is a Web Worker used for?
3. Can a worker directly read or change a page heading with `document`?
4. Which method sends data from the page to a worker?
5. Which event lets the page receive a worker message?
6. What global name represents the worker's own scope?
7. What kinds of values are suitable for a message between a page and worker?
8. Why should you run a worker example through a local development server?
9. What does the `new Worker()` constructor need to create a worker?
10. Why should a page check whether `Worker` is available?
11. How can a worker send a result back to the page?
12. Why should a worker validate message data?
13. How can a page display progress while a worker processes data?
14. What can happen if a worker sends progress after every tiny operation?
15. Which event can the page listen for when a worker script has an error?
16. What does `worker.terminate()` do?
17. Can you reuse the same worker after calling `terminate()`?
18. What option creates a module worker?
19. Name one task that may be suitable for a worker and one that should stay in the page.
20. Why does using a worker not automatically make every application faster?

## Coding challenges

### Challenge 1 - Calculate a number range

Create a page with two number fields and a Calculate button. Send the values to a worker, calculate their inclusive sum there, and display the result in the page. Validate that both inputs are safe integers and the ending number is not smaller than the starting number.

### Challenge 2 - Count matching items

Create a worker that receives an array of words and a search term. Count how many words match without regard to letter case. Send the count back and display it in the page. Keep the page responsive while the worker processes a large test list.

### Challenge 3 - Report calculation progress

Create a worker that processes a list in batches. Send progress messages after each batch and a final completion message. Show the percentage in the page and avoid sending a message for every item.

### Challenge 4 - Add a cancel button

Build a calculation that can be cancelled. Add a Cancel button that terminates the active worker, updates the status, and prevents the page from showing a result after cancellation. Create a new worker when the visitor starts another calculation.

### Challenge 5 - Build a worker-backed text summary

Send a long text string to a worker. Return the character count, word count, and number of lines in a plain object. Validate the input in the page and render the returned summary using DOM methods in the page script.

## Quick review

- Web Workers run JavaScript in a background thread separate from the page's main thread.
- The page and worker communicate with `postMessage()` and message events.
- A worker uses `self` and cannot directly manipulate the page DOM.
- Run worker examples through a local development server.
- Validate messages, handle errors, and choose useful progress intervals.
- Use `terminate()` to stop a worker, then create a new worker for later work.
- Use workers for suitable longer tasks, not for every small calculation.

| [Previous: Save Small Preferences with Web Storage](100-save-small-preferences-with-web-storage.md) | [Next: Receive Live Updates from a Server](102-receive-live-updates-from-a-server.md) |
| --- | ---: |

## References

- [Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)
