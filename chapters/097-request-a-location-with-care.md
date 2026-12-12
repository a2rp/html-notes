| [Previous: Use Browser APIs to Add Web Features](096-use-browser-apis-to-add-web-features.md) | [Next: Move Items with HTML Drag and Drop](098-move-items-with-html-drag-and-drop.md) |
| --- | ---: |

# 097 - Request a Location with Care

**Main idea:** Use the Geolocation API to request a device's location only when it helps with a clear feature, explain why you need it, and handle permission choices and errors respectfully.

**Prerequisites:** Chapters 001 to 096

## What geolocation does

The Geolocation API lets a web page ask the browser for the device's estimated location. The browser may use available signals such as GPS, nearby networks, or other device services. The result can include latitude, longitude, accuracy, and a timestamp. It is an estimate, not a promise of a perfectly exact position.

Geolocation is a browser API used from JavaScript. HTML provides a button and a place to show the result. CSS can style them. The browser controls the permission prompt and may let the visitor allow or deny access.

```text
Visitor activates a location button
        ↓
Page checks that geolocation is available
        ↓
Browser asks for permission when needed
        ↓
Success callback receives coordinates, or error callback receives a reason
```

## Put a clear action on the page

Do not request someone's location as soon as a page loads. First explain what the feature does and let the visitor start it.

```html
<section aria-labelledby="nearby-title">
    <h1 id="nearby-title">Find a nearby walking trail</h1>
    <p>
        Share your location to see trails near you. You can also enter a town
        name instead.
    </p>

    <button id="locate-button" type="button">Use my location</button>
    <p id="location-status" aria-live="polite">
        Your location has not been requested.
    </p>

    <form action="trails.html" method="get">
        <label for="town">Or search by town</label>
        <input id="town" name="town" type="search">
        <button type="submit">Search town</button>
    </form>
</section>
```

The manual town search is a useful alternative for visitors who do not want to share location or whose browser does not support the API.

## Check availability and request one position

The API is available as `navigator.geolocation`. Check for it before calling a method. `getCurrentPosition()` requests one position and accepts a success callback, an optional error callback, and an optional options object.

```html
<button id="locate-button" type="button">Use my location</button>
<p id="location-status" role="status">Your location has not been requested.</p>

<script>
    const locateButton = document.querySelector("#locate-button");
    const locationStatus = document.querySelector("#location-status");

    locateButton.addEventListener("click", () => {
        if (!navigator.geolocation) {
            locationStatus.textContent =
                "Location is not available here. Search by town instead.";
            return;
        }

        locationStatus.textContent = "Requesting your location...";

        navigator.geolocation.getCurrentPosition(
            (position) => {
                const latitude = position.coords.latitude;
                const longitude = position.coords.longitude;

                locationStatus.textContent =
                    `Latitude ${latitude}, longitude ${longitude}`;
            },
            () => {
                locationStatus.textContent =
                    "Location was not shared or could not be found.";
            },
            { timeout: 10000 },
        );
    });
</script>
```

The browser may show its own permission prompt. The page should not promise that permission will be granted. The visitor may decline, an earlier choice may already block the request, or the device may not find a position.

## Understand the position result

The success callback receives a `GeolocationPosition` object. Its `coords` property contains information about the estimated position.

```js
function showPosition(position) {
    const coordinates = position.coords;

    console.log(coordinates.latitude);
    console.log(coordinates.longitude);
    console.log(coordinates.accuracy);
    console.log(position.timestamp);
}
```

| Value | Meaning |
| --- | --- |
| `coords.latitude` | Estimated north-south position in decimal degrees |
| `coords.longitude` | Estimated east-west position in decimal degrees |
| `coords.accuracy` | Estimated horizontal accuracy in meters |
| `timestamp` | Time when the position data was obtained |

An accuracy value of `50` means the browser estimates the horizontal position within about 50 meters. A bigger number means a less precise estimate. Avoid presenting coordinates as more precise than their accuracy suggests.

## Show a useful accuracy message

You can explain how precise the result may be instead of showing only a long string of decimals:

```js
function showPosition(position) {
    const { latitude, longitude, accuracy } = position.coords;
    const status = document.querySelector("#location-status");

    status.textContent =
        `Location received. It may be within about ${Math.round(accuracy)} meters.`;

    console.log({ latitude, longitude });
}
```

The page still receives the coordinate values even if it chooses not to display them. Do not send or save them unless the feature requires it and the visitor understands what will happen.

## Handle the three common error codes

The error callback receives an object whose `code` identifies a common failure. Use the code to show an understandable message. Avoid displaying the browser's technical `message` directly to visitors.

```js
function showLocationError(error) {
    const status = document.querySelector("#location-status");

    if (error.code === error.PERMISSION_DENIED) {
        status.textContent =
            "Location permission was not granted. You can search by town instead.";
    } else if (error.code === error.POSITION_UNAVAILABLE) {
        status.textContent =
            "The device could not determine a location. Try again or search by town.";
    } else if (error.code === error.TIMEOUT) {
        status.textContent =
            "The location request took too long. Try again or search by town.";
    } else {
        status.textContent =
            "We could not get a location. Search by town instead.";
    }
}
```

| Code name | Common reason | Helpful response |
| --- | --- | --- |
| `PERMISSION_DENIED` | The visitor or page settings did not allow access | Explain that sharing is optional and offer another search method |
| `POSITION_UNAVAILABLE` | The device could not determine a position | Offer a retry and a manual alternative |
| `TIMEOUT` | The browser could not get a result before the time limit | Let the visitor retry or continue without location |

## Set options for a one-time request

The third argument to `getCurrentPosition()` is an options object. Common options are `enableHighAccuracy`, `timeout`, and `maximumAge`.

```js
navigator.geolocation.getCurrentPosition(
    showPosition,
    showLocationError,
    {
        enableHighAccuracy: false,
        timeout: 10000,
        maximumAge: 60000,
    },
);
```

- `enableHighAccuracy` asks for a more accurate result when the device can provide one. Higher accuracy may take longer or use more battery.
- `timeout` sets how long the browser should try before reporting a timeout.
- `maximumAge` says how old a cached position may be and still be reused. `0` asks for a fresh position rather than a cached result.

Choose options to match the feature. A general nearby search may not need the most precise result. A short timeout and a useful fallback can keep the page responsive.

## Check whether the page is in a secure context

Geolocation is restricted to secure contexts in supporting browsers. Use HTTPS on a deployed site. Local development on `localhost` is treated as secure by browsers for this purpose.

```js
if (!window.isSecureContext) {
    locationStatus.textContent =
        "Location needs a secure page. Open this site over HTTPS.";
} else if (!navigator.geolocation) {
    locationStatus.textContent =
        "Location is unavailable in this browser. Search by town instead.";
} else {
    locationStatus.textContent = "Choose Use my location to continue.";
}
```

The secure-context check does not replace the feature check or error callback. A secure page can still be blocked by browser settings, an embedded-page policy, or a visitor's permission choice.

## Create a map link after an explicit request

After a successful request, you can offer a link to open the coordinates in a map. This sends the coordinates to the map service only when the visitor follows the link.

```html
<p id="location-status" role="status">Choose Use my location to continue.</p>
<a id="map-link" hidden>Open these coordinates in a map</a>
```

```js
function showPosition(position) {
    const { latitude, longitude } = position.coords;
    const mapLink = document.querySelector("#map-link");

    mapLink.href =
        `https://www.openstreetmap.org/?mlat=${latitude}&mlon=${longitude}#map=16/${latitude}/${longitude}`;
    mapLink.hidden = false;
}
```

Coordinates are sensitive. Make it clear where a link goes, do not open or send the visitor's location to another service without explaining it, and avoid putting exact coordinates into a URL unless the visitor expects that action.

## Watch a position only when continuous updates are needed

`watchPosition()` registers callbacks that run when the browser receives new or updated location data. It returns an ID. Use `clearWatch()` with that ID when the visitor stops the feature.

```html
<button id="start-watching" type="button">Start location updates</button>
<button id="stop-watching" type="button" disabled>Stop updates</button>
<p id="tracking-status" role="status">Location updates are off.</p>
```

```js
const startButton = document.querySelector("#start-watching");
const stopButton = document.querySelector("#stop-watching");
const trackingStatus = document.querySelector("#tracking-status");
let watchId = null;

startButton.addEventListener("click", () => {
    if (!navigator.geolocation) {
        trackingStatus.textContent = "Location updates are unavailable.";
        return;
    }

    if (watchId !== null) {
        return;
    }

    trackingStatus.textContent = "Waiting for location updates...";
    watchId = navigator.geolocation.watchPosition(
        (position) => {
            const { latitude, longitude } = position.coords;
            trackingStatus.textContent =
                `Updated location: ${latitude}, ${longitude}`;
        },
        showLocationError,
        { timeout: 10000, maximumAge: 5000 },
    );

    startButton.disabled = true;
    stopButton.disabled = false;
});

stopButton.addEventListener("click", () => {
    if (watchId !== null) {
        navigator.geolocation.clearWatch(watchId);
        watchId = null;
    }

    trackingStatus.textContent = "Location updates are off.";
    startButton.disabled = false;
    stopButton.disabled = true;
});
```

Continuous updates are not the right choice for every page. Only start them for a feature that needs updates, make the active state clear, and provide an easy stop control. Also stop watching when the feature is no longer needed, such as when the visitor leaves the tracking screen.

## Keep a non-location option available

Location can fail or be declined, so make the main task possible without it. A nearby library finder could accept a town name or postal code. A delivery form could let the visitor enter an address. A weather page could let them choose a city.

```html
<form action="library-results.html" method="get">
    <label for="area">Town or postal code</label>
    <input id="area" name="area" autocomplete="postal-code" required>
    <button type="submit">Find libraries</button>
</form>
```

Never make a visitor grant location permission just to read basic page content or complete an unrelated task.

## Test location features

Test both permission choices and failure cases. On a real device, location results may differ from a development computer. Browsers also provide tools for simulating locations during development.

1. Test on HTTPS or on a local development server using `localhost`.
2. Activate the button and allow location. Confirm a useful result appears.
3. Test a denied permission and make sure the page continues to work.
4. Test when the browser does not support geolocation.
5. Test a timeout or unavailable position.
6. Confirm the visitor starts every location request with a clear action.
7. If using `watchPosition()`, verify the stop button calls `clearWatch()`.
8. Check that a manual search still works without location.
9. Make sure status messages are announced and understandable.
10. Confirm that location data is not saved or shared unexpectedly.

## Common mistakes

- Requesting location immediately on page load.
- Assuming the visitor will grant permission.
- Forgetting that geolocation requires a secure context.
- Checking permission support but not handling a failed request.
- Showing a generic error with no next step.
- Treating estimated coordinates as perfectly exact.
- Enabling high accuracy when a broad nearby search is enough.
- Starting `watchPosition()` without a way to stop it.
- Sharing coordinates through a map link without explaining the destination.
- Requiring location when a manual search could complete the task.

## Exercises

1. What does the Geolocation API ask the browser to provide?
2. Which object exposes the API to JavaScript?
3. Which method requests one position?
4. Which method can provide updates as the reported position changes?
5. What does the success callback receive?
6. Where are latitude and longitude stored in the returned object?
7. What does the `accuracy` value describe?
8. Name the three common geolocation error codes.
9. What should a page offer when permission is denied?
10. Why should a location button explain its purpose?
11. When does the browser generally require geolocation to run in a secure context?
12. What does the `timeout` option control?
13. What does `maximumAge` control?
14. Why might a broad nearby search leave `enableHighAccuracy` set to `false`?
15. What value does `watchPosition()` return?
16. Which method stops a watcher?
17. Why should continuous location updates have a visible stop control?
18. Give one example of a task that should work without location permission.
19. Why should coordinates not be described as perfectly exact?
20. List four cases you would test before releasing a location feature.

## Coding challenges

### Challenge 1 - Show one location on request

Build a page with a clear location button and a status message. Check for API support, request one position after activation, and display latitude, longitude, and estimated accuracy.

### Challenge 2 - Design helpful error messages

Extend the page to handle permission denial, unavailable position, and timeout separately. For each error, explain what happened in plain language and provide a manual next step.

### Challenge 3 - Add a town search fallback

Create a nearby service finder that can use a town or postal code when location is unavailable or declined. Make both ways to search visible and usable.

### Challenge 4 - Offer a map link

After a successful location request, create a link to show the coordinates on a map. Keep the link hidden until coordinates exist and label the destination clearly.

### Challenge 5 - Build a start and stop tracker

Use `watchPosition()` to display updates only after the visitor presses Start. Add a Stop button that calls `clearWatch()`, reset the interface state, and explain why tracking is active.

## Quick review

- Geolocation requests a device's estimated position through `navigator.geolocation`.
- `getCurrentPosition()` requests one result; `watchPosition()` requests updates.
- Ask only after explaining the feature and letting the visitor choose.
- Check support, use HTTPS, and handle permission, unavailable-position, and timeout errors.
- Position data includes coordinates, accuracy, and a timestamp.
- Use `clearWatch()` to stop continuous updates.
- Offer a manual alternative and do not collect or share location unexpectedly.

| [Previous: Use Browser APIs to Add Web Features](096-use-browser-apis-to-add-web-features.md) | [Next: Move Items with HTML Drag and Drop](098-move-items-with-html-drag-and-drop.md) |
| --- | ---: |

## References

- [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)
