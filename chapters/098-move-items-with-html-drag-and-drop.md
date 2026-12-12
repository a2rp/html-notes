| [Previous: Request a Location with Care](097-request-a-location-with-care.md) | [Next: Show Helpful Content with Native Popovers](099-show-helpful-content-with-native-popovers.md) |
| --- | ---: |

# 098 - Move Items with HTML Drag and Drop

**Main idea:** Make an item draggable, choose a valid drop target, and use drag events to transfer data and update the page when the visitor drops it.

**Prerequisites:** Chapters 001 to 097

## What drag and drop does

HTML drag and drop lets a visitor pick up an item, move it, and release it somewhere that accepts it. A kanban board, a playlist, and a file upload area are examples of interfaces that may use dragging.

The browser provides drag events and a `DataTransfer` object. HTML identifies the elements and drop areas. JavaScript decides what data to carry and what to do after a valid drop. CSS can show which area is ready to receive an item.

```text
Start dragging an item
        ↓
Put data into the drag operation
        ↓
Move over a valid drop target
        ↓
Allow the drop
        ↓
Read the data and update the page
```

## Make an element draggable

Use the `draggable` global attribute with the explicit value `"true"` to make an ordinary HTML element draggable. It is an enumerated attribute, not a Boolean attribute, so write the value instead of using a bare `draggable` attribute.

```html
<p id="field-notes" draggable="true">Field notes</p>
```

Use `draggable="false"` when you need to turn off drag behavior for an element. When the attribute is omitted, the browser's default behavior applies. For example, browsers commonly allow selected text, images, and links to be dragged.

## Learn the main drag events

| Event | Where it happens | Common use |
| --- | --- | --- |
| `dragstart` | On the item being dragged | Store data and mark the source |
| `drag` | Repeatedly on the source while dragging | Rarely needed for a basic page |
| `dragenter` | When a dragged item enters an element | Add drop feedback |
| `dragover` | Repeatedly on the element under the drag | Allow a drop with `preventDefault()` |
| `dragleave` | When the dragged item leaves an element | Remove drop feedback |
| `drop` | On a valid drop target | Read the data and handle the drop |
| `dragend` | On the original dragged item | Clean up after the drag finishes |

You will usually need `dragstart`, `dragover`, and `drop`. Add `dragleave` for visual feedback and `dragend` for cleanup.

## Store a value with DataTransfer

In the `dragstart` event, use `event.dataTransfer.setData()` to store a value and label its format. A simple string format such as `text/plain` is useful for IDs or short text.

```html
<p id="field-notes" draggable="true">Field notes</p>

<script>
    const note = document.querySelector("#field-notes");

    note.addEventListener("dragstart", (event) => {
        event.dataTransfer.setData("text/plain", event.currentTarget.id);
        event.dataTransfer.effectAllowed = "move";
    });
</script>
```

Here, the page stores the element ID, not a copy of the entire element's HTML. The data store can only be changed at the start of a drag operation. Keep the value small and use a format both the source and destination understand.

## Make an element a drop target

Most elements do not accept a dragged item by default. Call `event.preventDefault()` during `dragover` to tell the browser that the element can accept a drop.

```html
<p id="field-notes" draggable="true">Field notes</p>
<div id="reading-list">Drop notes here</div>

<script>
    const readingList = document.querySelector("#reading-list");

    readingList.addEventListener("dragover", (event) => {
        event.preventDefault();
    });
</script>
```

Without canceling the `dragover` event, the `drop` event normally will not run on that target. `preventDefault()` here means “allow this drop”, not “disable the whole browser”.

## Read the data when the visitor drops

The `drop` handler can read the stored value with `getData()`. Cancel the `drop` event to prevent the browser's default handling, then validate the value before using it.

```html
<p id="field-notes" draggable="true">Field notes</p>
<div id="reading-list">Drop notes here</div>

<script>
    const note = document.querySelector("#field-notes");
    const readingList = document.querySelector("#reading-list");

    note.addEventListener("dragstart", (event) => {
        event.dataTransfer.setData("text/plain", event.currentTarget.id);
    });

    readingList.addEventListener("dragover", (event) => {
        event.preventDefault();
    });

    readingList.addEventListener("drop", (event) => {
        event.preventDefault();

        const draggedId = event.dataTransfer.getData("text/plain");
        const draggedNote = document.getElementById(draggedId);

        if (draggedNote === note) {
            readingList.append(draggedNote);
        }
    });
</script>
```

The example checks that the ID matches the note this page expects. Never assume that transferred data is valid just because it came from a drag event.

## Build a small two-list board

This example lets a visitor drag tasks between two lists. It also includes a form control that performs the same action without dragging. The select menus and button work with a keyboard, mouse, or touch tap.

```html
<main>
    <h1>Reading plan</h1>

    <div class="board">
        <section aria-labelledby="todo-heading">
            <h2 id="todo-heading">To do</h2>
            <ul class="drop-zone" id="todo-list">
                <li id="task-coast" data-task draggable="true">Read the coast guide</li>
                <li id="task-birds" data-task draggable="true">Identify three birds</li>
            </ul>
        </section>

        <section aria-labelledby="done-heading">
            <h2 id="done-heading">Completed</h2>
            <ul class="drop-zone" id="done-list"></ul>
        </section>
    </div>

    <form id="move-form">
        <label for="task-choice">Choose a task</label>
        <select id="task-choice">
            <option value="task-coast">Read the coast guide</option>
            <option value="task-birds">Identify three birds</option>
        </select>

        <label for="list-choice">Move it to</label>
        <select id="list-choice">
            <option value="todo-list">To do</option>
            <option value="done-list">Completed</option>
        </select>

        <button type="submit">Move task</button>
    </form>

    <p id="board-status" role="status" aria-live="polite">
        Choose a task or drag it to another list.
    </p>
</main>
```

```css
.board {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
}

.drop-zone {
    min-height: 10rem;
    padding: 1rem;
    border: 2px dashed #687386;
    border-radius: 0.5rem;
}

[data-task] {
    margin-block: 0.5rem;
    padding: 0.75rem;
    background: #edf3fa;
    cursor: grab;
}

[data-task]:active {
    cursor: grabbing;
}

.drop-zone.is-ready {
    border-color: #145c2e;
    background: #edf8ef;
}

@media (max-width: 38rem) {
    .board {
        grid-template-columns: 1fr;
    }
}
```

```js
const taskLists = [
    document.querySelector("#todo-list"),
    document.querySelector("#done-list"),
];
const boardStatus = document.querySelector("#board-status");
const moveForm = document.querySelector("#move-form");

function moveTask(taskId, destination) {
    const task = document.getElementById(taskId);

    if (!task || !task.matches("[data-task]") || !taskLists.includes(destination)) {
        boardStatus.textContent = "That task could not be moved.";
        return;
    }

    destination.append(task);
    const listName = destination.id === "done-list" ? "Completed" : "To do";
    boardStatus.textContent = `${task.textContent} moved to ${listName}.`;
}

document.querySelectorAll("[data-task]").forEach((task) => {
    task.addEventListener("dragstart", (event) => {
        event.dataTransfer.setData("text/plain", event.currentTarget.id);
        event.dataTransfer.effectAllowed = "move";
    });
});

taskLists.forEach((list) => {
    list.addEventListener("dragover", (event) => {
        event.preventDefault();
        event.dataTransfer.dropEffect = "move";
        list.classList.add("is-ready");
    });

    list.addEventListener("dragleave", (event) => {
        if (!event.relatedTarget || !list.contains(event.relatedTarget)) {
            list.classList.remove("is-ready");
        }
    });

    list.addEventListener("drop", (event) => {
        event.preventDefault();
        list.classList.remove("is-ready");
        const taskId = event.dataTransfer.getData("text/plain");
        moveTask(taskId, list);
    });
});

moveForm.addEventListener("submit", (event) => {
    event.preventDefault();

    const taskId = document.querySelector("#task-choice").value;
    const destinationId = document.querySelector("#list-choice").value;
    const destination = document.getElementById(destinationId);

    moveTask(taskId, destination);
});
```

The `moveTask()` function is shared by the drag-and-drop handler and the form. Keeping the page update in one function prevents the two interaction methods from behaving differently.

## Show clear feedback while dragging

Visitors should be able to tell which item they picked up and where they can drop it. A focus style, a changed cursor, and a visible target style can help. Do not use color as the only feedback.

```css
.drop-zone.is-ready {
    border-style: solid;
    border-width: 3px;
}
```

Native drag gestures are not a dependable way for every visitor to operate a page. Provide another way to perform the same action using ordinary buttons or form controls. This helps keyboard users and visitors who use touch, a stylus, or a pointer that is difficult to drag precisely.

## Use DataTransfer safely

Treat dragged data as input. It can come from another page or application, especially when your drop target accepts outside content. Use a known data type, validate values, and update the page with safe DOM methods.

```js
dropZone.addEventListener("drop", (event) => {
    event.preventDefault();

    const label = event.dataTransfer.getData("text/plain").trim();

    if (label.length > 0 && label.length <= 80) {
        const item = document.createElement("li");
        item.textContent = label;
        dropZone.append(item);
    }
});
```

Using `textContent` treats the dropped value as text. Avoid placing untrusted data into `innerHTML`, where it could be interpreted as markup.

## Reorder items instead of moving between lists

Drag and drop can reorder cards in one list as well. The interface needs to detect where in the list the item was dropped and insert it at that position. That takes more logic than appending an item to the end.

For a small beginner project, first make a reliable move-to-list feature. Then add reordering as a separate improvement. Keep a non-drag method for choosing a position, such as “Move up”, “Move down”, or a position field with a button.

## Support keyboard and pointer alternatives

The native drag operation itself is not a complete keyboard interaction. Make the alternative controls focusable and use real buttons, labels, and selects. Test that someone can complete the same task without performing a drag.

```html
<label for="position">Place this item at position</label>
<input id="position" name="position" type="number" min="1" value="1">
<button type="button">Move item</button>
```

A single click or tap on “Move item” should perform the same action as dragging. If the task is to move an item between columns, offer a destination select. If it is to reorder a list, offer “Move up” and “Move down” buttons.

## Understand the basic event sequence

For a successful custom drag operation, the events commonly follow this order:

1. The browser fires `dragstart` on the draggable item.
2. The page stores an ID or other small value with `setData()`.
3. The browser fires `dragover` repeatedly as the pointer moves across a target.
4. The drop target cancels `dragover` with `preventDefault()` to accept the drop.
5. The browser fires `drop` on the accepted target.
6. The page reads the value with `getData()` and handles the drop.
7. The browser fires `dragend` on the original item whether or not the drop succeeded.

You usually read drag data in the `drop` handler. The browser restricts when the drag data store can be read or changed.

## Common mistakes

- Writing `<div draggable>` instead of `draggable="true"`.
- Expecting a drop event without allowing the target in `dragover`.
- Forgetting `event.preventDefault()` in the `drop` handler.
- Trying to read `DataTransfer` after the drag operation has ended.
- Passing entire HTML strings when a small ID is enough.
- Trusting an ID or text value before validating it.
- Updating with `innerHTML` when dropped data is untrusted.
- Giving no visual indication that a drop target is ready.
- Providing dragging as the only way to move or reorder an item.
- Assuming every touch device supports the same native drag behavior.
- Forgetting to tell users when an item was moved.

## Exercises

1. What does the `draggable` attribute enable?
2. Why should you write `draggable="true"` instead of just `draggable`?
3. Name three HTML elements or content types that browsers may allow users to drag by default.
4. Which event fires when a drag begins?
5. Which event is used to store drag data?
6. What does `DataTransfer.setData()` do?
7. Which event should a drop target cancel to allow a drop?
8. Why does the drop target call `preventDefault()` during `dragover`?
9. Which event handles an accepted drop?
10. Which method reads a stored plain-text value?
11. Why should a page validate a dragged element ID?
12. What does `effectAllowed = "move"` communicate?
13. What does `dropEffect = "move"` communicate?
14. Which event fires on the source when the drag operation ends?
15. Why is `textContent` safer than `innerHTML` for untrusted dropped text?
16. Why should a drag interface include a non-drag alternative?
17. Name a keyboard-accessible control that can move an item between lists.
18. How can CSS show that a drop target is ready?
19. Why should a page announce or display that an item moved?
20. List four steps you would test in a drag-and-drop interface.

## Coding challenges

### Challenge 1 - Create a single drop zone

Make one draggable note and one drop zone. Store the note's ID at drag start, allow the target during `dragover`, and append the note after a valid drop.

### Challenge 2 - Build a two-column task board

Create To do and Completed lists. Let visitors drag tasks between them, validate the transferred ID, and show a message after a task moves.

### Challenge 3 - Add a no-drag alternative

Extend the task board with selects and a button that move the selected task to either list. Make sure it works with keyboard, mouse, and touch taps.

### Challenge 4 - Add target feedback

Change a drop zone's appearance on `dragover` and reset it on `dragleave` and `drop`. Add another cue besides color so the target remains identifiable.

### Challenge 5 - Create a safe text drop area

Accept plain text from a drag operation. Trim it, set a reasonable length limit, create an element, and insert the value with `textContent`. Explain why the target should reject unexpected data.

## Quick review

- Set `draggable="true"` on an element that visitors can drag.
- Put data into `DataTransfer` during `dragstart` and read it in `drop`.
- Cancel `dragover` with `preventDefault()` to make an element a drop target.
- Validate transferred values and insert untrusted text safely.
- Give clear visual and spoken feedback when an item moves.
- Include an equivalent button or form control so visitors do not have to drag.
- Test with keyboard, mouse, touch, and the browsers your visitors use.

| [Previous: Request a Location with Care](097-request-a-location-with-care.md) | [Next: Show Helpful Content with Native Popovers](099-show-helpful-content-with-native-popovers.md) |
| --- | ---: |

## References

- [HTML Drag and Drop API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)
