| [Previous: Show Helpful Content with Native Popovers](099-show-helpful-content-with-native-popovers.md) | [Next: Run Heavy Tasks with Web Workers](101-run-heavy-tasks-with-web-workers.md) |
| --- | ---: |

# 100 - Save Small Preferences with Web Storage

**Main idea:** Use `localStorage` or `sessionStorage` to keep small string values in the browser for the current website.

**Prerequisites:** Chapters 001 to 099

## What Web Storage is

Web Storage is a browser API for saving small key-value pairs. A key is a name, and its value is text. JavaScript can save a value, read it later, update it, or remove it.

```text
Key                 Value
"theme"             "dark"
"reading-progress"  "4"
```

The two storage areas are `localStorage` and `sessionStorage`. Both are associated with a website origin, which includes its scheme, host, and port. A site on `https://example.com` has a separate storage area from a site on `http://example.com` or `https://shop.example.com`.

## Compare localStorage and sessionStorage

| Storage area | How long it usually lasts | Shared between |
| --- | --- | --- |
| `localStorage` | Across browser restarts until the value is removed or browser data is cleared | Pages and tabs with the same origin |
| `sessionStorage` | For the current tab's page session | Same-origin pages within that tab |

Use `localStorage` for a small preference that should remain on future visits, such as a chosen display mode. Use `sessionStorage` for a temporary value that should be available while someone works in one tab, such as a short-lived form draft.

Storage behavior can be affected by privacy settings, private browsing, browser policies, and available space. Do not promise that a value will always be saved forever.

## Save and read a string

Use `setItem()` to save a value and `getItem()` to read it. These methods take the key as a string.

```js
localStorage.setItem("favorite-trail", "Pine Ridge");

const trail = localStorage.getItem("favorite-trail");
console.log(trail); // "Pine Ridge"
```

If the key does not exist, `getItem()` returns `null`:

```js
const savedTrail = localStorage.getItem("favorite-trail");

if (savedTrail === null) {
    console.log("No trail has been saved yet.");
} else {
    console.log(`Last selected trail: ${savedTrail}`);
}
```

Use the storage methods instead of treating storage like a regular object. `setItem("theme", "dark")` makes the key explicit and avoids conflicts with built-in object properties.

## Update and remove a value

Calling `setItem()` with a key that already exists replaces that key's value. Use `removeItem()` to delete one key.

```js
localStorage.setItem("favorite-trail", "Pine Ridge");
localStorage.setItem("favorite-trail", "Cedar Loop");

console.log(localStorage.getItem("favorite-trail")); // "Cedar Loop"

localStorage.removeItem("favorite-trail");
console.log(localStorage.getItem("favorite-trail")); // null
```

The `clear()` method removes every item from the current storage area for the current origin. It can erase unrelated preferences saved by another part of your site, so use it only when you really intend to clear all of that origin's data.

```js
localStorage.clear(); // Removes all keys for this origin's localStorage
```

## Store numbers as text

Web Storage stores strings. Convert values to numbers when you read them back.

```js
localStorage.setItem("completed-lessons", String(3));

const savedCount = localStorage.getItem("completed-lessons");
const lessonCount = Number(savedCount);

console.log(lessonCount + 1); // 4
```

Check missing or invalid data before using a number:

```js
const savedCount = localStorage.getItem("completed-lessons");
const parsedCount = Number(savedCount);
const lessonCount = Number.isFinite(parsedCount) && parsedCount >= 0
    ? parsedCount
    : 0;
```

If `savedCount` is `null`, `Number(null)` is `0`. For data where that difference matters, check for `null` separately before converting.

## Save an array or object with JSON

Storage cannot save a JavaScript array or object directly as a structured value. Convert it to JSON text with `JSON.stringify()` before saving, then use `JSON.parse()` after reading it.

```js
const settings = {
    theme: "dark",
    textSize: "large",
};

localStorage.setItem("page-settings", JSON.stringify(settings));

const savedText = localStorage.getItem("page-settings");
const savedSettings = savedText === null ? null : JSON.parse(savedText);

console.log(savedSettings?.theme); // "dark"
```

If you pass an object to `setItem()` without converting it, it becomes a generic string such as `"[object Object]"`, which does not preserve the object's fields.

## Handle invalid or old JSON

Stored values might be missing, damaged, edited, or left over from an older version of your page. `JSON.parse()` throws an error when the text is not valid JSON, so catch that error and choose a safe default.

```js
function readSettings() {
    try {
        const savedText = localStorage.getItem("page-settings");

        if (savedText === null) {
            return { theme: "light" };
        }

        const settings = JSON.parse(savedText);

        if (!settings || typeof settings !== "object") {
            return { theme: "light" };
        }

        return {
            theme: settings.theme === "dark" ? "dark" : "light",
        };
    } catch {
        return { theme: "light" };
    }
}
```

Validate the values you read. Storage belongs to the visitor's browser and can be changed outside your current page.

## Save a display preference

Here is a small example that remembers whether a visitor selected dark display mode:

```html
<label>
    <input id="dark-mode" type="checkbox">
    Use dark mode
</label>
<p id="save-status" role="status" aria-live="polite"></p>
```

```js
const darkMode = document.querySelector("#dark-mode");
const saveStatus = document.querySelector("#save-status");
const THEME_KEY = "site-theme";

try {
    darkMode.checked = localStorage.getItem(THEME_KEY) === "dark";
} catch {
    saveStatus.textContent = "This browser is not allowing preferences to be read.";
}

darkMode.addEventListener("change", () => {
    const theme = darkMode.checked ? "dark" : "light";
    document.documentElement.dataset.theme = theme;

    try {
        localStorage.setItem(THEME_KEY, theme);
        saveStatus.textContent = "Your display preference was saved.";
    } catch {
        saveStatus.textContent = "Your display changed, but could not be saved.";
    }
});
```

The page updates immediately even if storage is unavailable. The `try` blocks handle errors that can happen while reading or writing browser storage.

## Use sessionStorage for a temporary draft

A small draft can remain available while a visitor navigates within the same tab. Here is a simple text-area example:

```html
<label for="draft">Your field note</label>
<textarea id="draft" rows="5"></textarea>
<button id="clear-draft" type="button">Clear draft</button>
<p id="draft-status" role="status" aria-live="polite"></p>
```

```js
const draft = document.querySelector("#draft");
const clearDraft = document.querySelector("#clear-draft");
const draftStatus = document.querySelector("#draft-status");
const DRAFT_KEY = "current-field-note";

try {
    draft.value = sessionStorage.getItem(DRAFT_KEY) ?? "";
} catch {
    draftStatus.textContent = "A draft could not be restored in this tab.";
}

draft.addEventListener("input", () => {
    try {
        sessionStorage.setItem(DRAFT_KEY, draft.value);
        draftStatus.textContent = "Draft saved in this tab.";
    } catch {
        draftStatus.textContent = "This draft could not be saved.";
    }
});

clearDraft.addEventListener("click", () => {
    try {
        sessionStorage.removeItem(DRAFT_KEY);
        draft.value = "";
        draftStatus.textContent = "Draft cleared.";
    } catch {
        draftStatus.textContent = "The saved draft could not be cleared.";
    }
});
```

This example is for a small, temporary draft, not a guarantee that a visitor's writing will always be retained. Tell the visitor when the draft cannot be saved.

## Listen for changes in another tab

The `storage` event fires in other same-origin documents when a storage value changes. It does not fire in the same document that made the change.

```js
window.addEventListener("storage", (event) => {
    if (event.storageArea !== localStorage) {
        return;
    }

    if (event.key === "site-theme") {
        const theme = event.newValue === "dark" ? "dark" : "light";
        document.documentElement.dataset.theme = theme;
    }
});
```

For `localStorage`, this can keep another open tab in sync. For `sessionStorage`, storage changes are limited to same-origin documents within the same tab. Update the current page directly after writing because it will not receive its own `storage` event.

## Know what not to store

Web Storage is available to JavaScript running on the same origin. Do not store passwords, payment details, private API keys, session secrets, or sensitive personal information there. A script vulnerability on your site could expose stored values, and visitors can change browser storage themselves.

Use it for small convenience values, such as:

- A chosen color theme.
- Whether a short tip was dismissed.
- A small preference for table sorting.
- A temporary draft that has a clear status and backup plan.

Do not use it as a secure database, as proof that a user is signed in, or as the only copy of important data. A server must verify important user or payment information.

## Keep the amount of data small

`localStorage` and `sessionStorage` operations are synchronous. Reading or writing large amounts of data can block other JavaScript work. Use Web Storage for small preferences. For larger structured data or more advanced offline behavior, use a storage option designed for that job, such as IndexedDB.

Web Storage also has a browser-managed size limit. A write can fail if the limit is reached or if browser settings prevent storage. Keep error handling around operations that need to succeed.

## Compare Web Storage with cookies

Both cookies and Web Storage can keep data in a browser, but they work differently. Web Storage is read and written by page JavaScript and is not automatically attached to every HTTP request. Cookies can be sent with requests according to their settings and are often used for server-managed session behavior.

Do not choose a storage method just because it is easy. Consider whether the server needs the value, whether it is sensitive, how long it should last, and what security protections apply.

## Common mistakes

- Expecting Web Storage to save objects without converting them to JSON text.
- Forgetting that values read from storage are strings.
- Assuming `localStorage` and `sessionStorage` are shared across different origins.
- Expecting `sessionStorage` to stay after its tab's page session ends.
- Assuming storage is always available or that every write succeeds.
- Calling `JSON.parse()` without handling invalid stored text.
- Using `clear()` when only one key should be removed.
- Expecting a `storage` event in the same page that wrote the value.
- Saving secrets or sensitive account information in browser storage.
- Storing large datasets in synchronous Web Storage.
- Trusting saved values without validating them.

## Exercises

1. What two parts make up a Web Storage entry?
2. Which storage area normally remains after the browser is closed and reopened?
3. Which storage area is scoped to a tab's page session?
4. What is an origin, and why does it matter for storage?
5. Which method saves a value under a key?
6. What does `getItem()` return when the key does not exist?
7. Which method deletes one key?
8. Why should you be careful with `clear()`?
9. What type of value does Web Storage store?
10. Which methods convert an object to JSON text and back?
11. What can happen if `JSON.parse()` receives invalid text?
12. Why should saved values be validated after they are read?
13. Does a `storage` event fire in the same page that changed the value?
14. Which other documents can receive a `localStorage` change event?
15. Give one example of a suitable `sessionStorage` value.
16. Give two examples of data that should not be saved in Web Storage.
17. Why can saving a large amount of data affect page responsiveness?
18. Are Web Storage values automatically sent with every HTTP request?
19. What should a page do if the browser blocks a storage write?
20. When might IndexedDB be more appropriate than Web Storage?

## Coding challenges

### Challenge 1 - Remember a theme choice

Create a light and dark mode checkbox. Apply the chosen theme immediately, save it with `localStorage`, and restore it on a later visit. Show a message when saving is unavailable.

### Challenge 2 - Build a small reading list

Let a visitor add and remove short book titles. Save the array as JSON, restore it when the page opens, and validate that loaded data is an array of strings.

### Challenge 3 - Create a one-tab draft

Build a small note form that saves its text in `sessionStorage`. Add a clear button and a status message. Explain what happens when the visitor closes the tab.

### Challenge 4 - Sync a preference between tabs

Open the same page in two tabs. Change a preference in one tab and use the `storage` event to update the other. Also update the tab that made the change directly.

### Challenge 5 - Add a safe clear control

Create a button that removes one chosen preference with `removeItem()`. Add a separate “clear this site's saved settings” action that uses `clear()` only after a clear confirmation.

## Quick review

- Web Storage saves small key-value pairs as strings for an origin.
- `localStorage` normally persists across browser restarts; `sessionStorage` is scoped to a tab's page session.
- Use `setItem()`, `getItem()`, `removeItem()`, and `clear()` for storage operations.
- Use JSON to serialize arrays and objects, and catch parse errors.
- Handle unavailable storage and validate every value you read.
- The `storage` event updates other matching documents, not the document that wrote the value.
- Keep secrets and sensitive data out of Web Storage.
- Keep data small because Web Storage operations are synchronous.

| [Previous: Show Helpful Content with Native Popovers](099-show-helpful-content-with-native-popovers.md) | [Next: Run Heavy Tasks with Web Workers](101-run-heavy-tasks-with-web-workers.md) |
| --- | ---: |

## References

- [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
