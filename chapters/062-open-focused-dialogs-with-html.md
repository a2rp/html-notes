| [Previous: Build a Thoughtful Blog with Semantic HTML](061-build-a-thoughtful-blog-with-semantic-html.md) | [Next: Reveal Extra Content with Native Disclosures](063-reveal-extra-content-with-native-disclosures.md) |
| --- | ---: |

# 062 - Open Focused Dialogs with HTML

**Main idea:** The `<dialog>` element creates a native dialog box. Use JavaScript methods or newer button commands to open it, and choose whether it should block the rest of the page.

**Prerequisites:** Chapters 001 to 061

## What is a dialog?

A dialog is a small interface that asks the reader to notice or do something without leaving the current page. It can show a confirmation, collect a short response, or display an important message.

The `<dialog>` element gives the browser information about this interface. When opened as a modal dialog, the browser places it above the page, moves keyboard focus into it, prevents interaction with the content behind it, and lets the reader close it with the Escape key.

```html
<dialog>
    <h2>Changes saved</h2>
    <p>Your draft is ready to review.</p>
</dialog>
```

Without an `open` attribute or an opening method, the dialog is hidden. A dialog alone does not provide a button to open or close itself. Add controls and decide how they work.

## Open a modal dialog

A modal dialog requires the reader to respond before using the rest of the page. Call `showModal()` to open one. A modal dialog enters the browser's top layer, so it appears above other page content and its backdrop can be styled.

```html
<button id="open-help" type="button">Open help</button>

<dialog id="help-dialog" aria-labelledby="help-title">
    <h2 id="help-title">Need a hand?</h2>
    <p>Choose a topic in the help menu to find an answer.</p>
    <button id="close-help" type="button">Close help</button>
</dialog>

<script>
    const helpDialog = document.querySelector("#help-dialog");
    const openHelpButton = document.querySelector("#open-help");
    const closeHelpButton = document.querySelector("#close-help");

    openHelpButton.addEventListener("click", () => {
        helpDialog.showModal();
    });

    closeHelpButton.addEventListener("click", () => {
        helpDialog.close();
    });
</script>
```

The heading gives the dialog a name through `aria-labelledby`. The close button is inside the dialog so a reader can find it after the dialog opens. The Escape key also closes a modal dialog by default.

## Open a non-modal dialog

Call `show()` when the dialog should appear without blocking the rest of the page. The page remains available while the non-modal dialog is open. It does not receive the modal backdrop and does not have the same Escape behavior as a modal dialog.

```html
<button id="open-tip" type="button">Show reading tip</button>

<dialog id="reading-tip" aria-labelledby="tip-title">
    <h2 id="tip-title">Reading tip</h2>
    <p>Use the contents list to jump to a section.</p>
    <button id="close-tip" type="button">Close tip</button>
</dialog>

<script>
    const readingTip = document.querySelector("#reading-tip");

    document.querySelector("#open-tip").addEventListener("click", () => {
        readingTip.show();
    });

    document.querySelector("#close-tip").addEventListener("click", () => {
        readingTip.close();
    });
</script>
```

Use non-modal dialogs for small notices or helper panels that do not need to stop the reader. If the reader must answer before continuing, use `showModal()` instead.

## Understand the `open` attribute

The `open` attribute makes a dialog visible in the document when the page loads:

```html
<dialog open>
    <h2>Today's notice</h2>
    <p>The reading room closes at 4 p.m.</p>
</dialog>
```

This is an open non-modal dialog. The attribute does not call `showModal()` and does not make the rest of the page inert. For an interface that opens after a button press, leave off `open` and use a method such as `showModal()`.

## Close a dialog with a button

Call `close()` to close an open dialog. You can pass a short value to describe the result:

```html
<button id="open-plan" type="button">View trip plan</button>

<dialog id="trip-plan" aria-labelledby="plan-title">
    <h2 id="plan-title">Saturday walk</h2>
    <p>Meet at the station entrance at 9 a.m.</p>
    <button id="close-plan" type="button">Done</button>
</dialog>

<script>
    const tripPlan = document.querySelector("#trip-plan");

    document.querySelector("#open-plan").addEventListener("click", () => {
        tripPlan.showModal();
    });

    document.querySelector("#close-plan").addEventListener("click", () => {
        tripPlan.close("read");
    });
</script>
```

After the dialog closes, its `returnValue` contains the value passed to `close()`:

```js
tripPlan.addEventListener("close", () => {
    console.log(tripPlan.returnValue);
});
```

The `close` event runs after the dialog has closed. It can be useful when the page needs to respond to the result.

## Use a form to close a dialog

A form with `method="dialog"` closes its containing dialog when it is submitted. The browser uses the activated submit button's `value` as the dialog's `returnValue`.

```html
<dialog id="save-dialog" aria-labelledby="save-title">
    <form method="dialog">
        <h2 id="save-title">Save this draft?</h2>
        <p>You can keep editing it later.</p>
        <button value="keep-editing">Keep editing</button>
        <button value="save">Save draft</button>
    </form>
</dialog>
```

The two buttons submit the form and close the dialog. No JavaScript is needed just to close it. JavaScript is still useful if the rest of the page needs to act on the chosen value.

```js
const saveDialog = document.querySelector("#save-dialog");

saveDialog.addEventListener("close", () => {
    if (saveDialog.returnValue === "save") {
        console.log("The reader chose to save the draft.");
    }
});
```

If a form contains a button that should not submit, write `type="button"` on that button. Buttons inside a form submit by default.

## React to the Escape key

The `cancel` event fires when a reader tries to dismiss a modal dialog with the Escape key. The default behavior closes the dialog. Most dialogs should allow this so readers can leave when they need to.

```js
const noticeDialog = document.querySelector("#notice-dialog");

noticeDialog.addEventListener("cancel", () => {
    console.log("The reader dismissed the notice with Escape.");
});
```

You can prevent the default close behavior, but do so only when there is a strong reason. Blocking a reader from dismissing a dialog can make a page frustrating or inaccessible.

```js
noticeDialog.addEventListener("cancel", (event) => {
    event.preventDefault();
    console.log("The dialog remains open.");
});
```

The event handler does not close the dialog by itself. In the second example, `preventDefault()` deliberately cancels the browser's normal close action.

## Style a dialog with CSS

The dialog element can be styled like other elements. The browser provides a default position and some default spacing. Set your own dimensions, colors, border, and shadow to fit the page.

```html
<dialog class="welcome-dialog" aria-labelledby="welcome-title">
    <p class="eyebrow">Welcome back</p>
    <h2 id="welcome-title">Your reading list is ready.</h2>
    <p>Pick up where you left off or explore a new topic.</p>
    <button type="button" id="welcome-close">Continue reading</button>
</dialog>
```

```css
.welcome-dialog {
    width: min(32rem, calc(100% - 2rem));
    padding: 2rem;
    border: 1px solid #263d43;
    border-radius: 1rem;
    background: #f7f3e9;
    color: #172b32;
    box-shadow: 0 1.5rem 5rem rgba(10, 20, 24, 0.28);
}

.welcome-dialog::backdrop {
    background: rgba(12, 25, 30, 0.68);
}

.welcome-dialog button {
    padding: 0.75rem 1rem;
    border: 0;
    border-radius: 0.5rem;
    background: #e96f52;
    color: #172b32;
    font: inherit;
    font-weight: 700;
    cursor: pointer;
}
```

The `::backdrop` pseudo-element styles the layer behind a modal dialog. It appears when the dialog is opened with `showModal()`, not with `show()`.

## Add a smooth open state

The browser controls when a dialog enters the top layer. A basic CSS transition on `opacity` alone may not work as expected because the dialog is also hidden and shown. Newer CSS can transition discrete display and top-layer changes, but this requires modern browser support.

For a beginner project, first make sure the dialog is clear and usable without animation. If you add an animation, respect reduced motion preferences:

```css
@media (prefers-reduced-motion: no-preference) {
    .welcome-dialog {
        animation: dialog-arrive 180ms ease-out;
    }

    @keyframes dialog-arrive {
        from {
            opacity: 0;
            transform: translateY(0.75rem) scale(0.98);
        }

        to {
            opacity: 1;
            transform: translateY(0) scale(1);
        }
    }
}
```

This simple entrance animation applies when the dialog becomes displayed. More advanced exit animations need coordination with the dialog's closing lifecycle and are not required for a useful dialog.

## Open a dialog with HTML button commands

Newer browsers can connect buttons to dialogs with the `commandfor` and `command` attributes. This can open or close a dialog without writing JavaScript for those actions:

```html
<button type="button" commandfor="quick-note" command="show-modal">
    Write a quick note
</button>

<dialog id="quick-note" aria-labelledby="quick-note-title">
    <h2 id="quick-note-title">Quick note</h2>
    <p>Your note can go here.</p>
    <button type="button" commandfor="quick-note" command="close">Close</button>
</dialog>
```

`commandfor` names the target dialog by its `id`. `command="show-modal"` opens it as a modal, and `command="close"` closes it. These button commands are newer than `showModal()` and `close()`. Check support for the browsers your project needs, or use JavaScript methods when broader support is important.

## Choose the right kind of overlay

Dialogs and disclosures solve different problems:

| Interface | Use it when | Typical example |
| --- | --- | --- |
| Modal `<dialog>` | The reader needs to make a decision before continuing | Confirming an important action |
| Non-modal `<dialog>` | A separate panel should appear while the page remains usable | A small helper window |
| `<details>` | Extra content should expand inline with the page | An FAQ answer |
| Popover | A lightweight hint or menu should appear without taking over the page | A short tooltip or action menu |

Do not use a modal dialog for every message. If content belongs in the normal reading flow, keep it in the page. If the reader must answer or dismiss an interruption, a modal dialog may be appropriate.

## Make dialogs easier to use

- Give each dialog an informative heading and connect it with `aria-labelledby`.
- Put a visible close, cancel, or continue control inside the dialog.
- Use `showModal()` when the reader must deal with the dialog before using the page.
- Keep the Escape key behavior unless there is a specific reason to prevent it.
- Use clear button labels such as "Delete draft" and "Keep draft" instead of ambiguous labels such as "Yes" and "No".
- Keep the dialog short enough to fit on a small screen and allow its content to scroll when needed.
- Do not place essential information only in a dialog that opens automatically.
- Test that keyboard focus can reach every control and that focus returns sensibly after closing.
- Avoid opening several modal dialogs on top of one another.

## Complete example: confirm a draft action

This complete example asks a reader whether to discard an unsaved draft. The modal can be dismissed with Escape, a cancel button, or a choice in the form. The selected button value can be read after the dialog closes.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Draft desk</title>
        <style>
            body {
                min-height: 100vh;
                margin: 0;
                display: grid;
                place-items: center;
                background: #e9eee9;
                color: #172b32;
                font-family: Arial, sans-serif;
            }

            main {
                width: min(34rem, calc(100% - 2rem));
                padding: 2rem;
                border: 1px solid #bdc9c1;
                border-radius: 1rem;
                background: #fffdf7;
            }

            button {
                padding: 0.75rem 1rem;
                border: 1px solid #172b32;
                border-radius: 0.5rem;
                background: #172b32;
                color: white;
                font: inherit;
                cursor: pointer;
            }

            button:focus-visible {
                outline: 3px solid #e96f52;
                outline-offset: 3px;
            }

            dialog {
                width: min(28rem, calc(100% - 2rem));
                padding: 1.5rem;
                border: 1px solid #bdc9c1;
                border-radius: 1rem;
                color: #172b32;
            }

            dialog::backdrop {
                background: rgba(23, 43, 50, 0.68);
            }

            dialog form {
                display: flex;
                flex-wrap: wrap;
                gap: 0.75rem;
            }

            dialog h2,
            dialog p {
                flex-basis: 100%;
                margin: 0;
            }

            dialog p {
                margin-bottom: 1rem;
                line-height: 1.6;
            }

            dialog button[value="discard"] {
                border-color: #a43f2c;
                background: #a43f2c;
            }

            dialog button[value="keep"] {
                background: #fffdf7;
                color: #172b32;
            }

            #result {
                min-height: 1.5em;
                font-weight: 700;
            }
        </style>
    </head>
    <body>
        <main>
            <h1>Draft desk</h1>
            <p>Your article has edits that have not been saved.</p>
            <button id="discard-button" type="button">Discard this draft</button>
            <p id="result" aria-live="polite"></p>
        </main>

        <dialog id="discard-dialog" aria-labelledby="dialog-title" aria-describedby="dialog-description">
            <form method="dialog">
                <h2 id="dialog-title">Discard your draft?</h2>
                <p id="dialog-description">This removes the current draft from this page. You can keep editing instead.</p>
                <button value="keep">Keep editing</button>
                <button value="discard">Discard draft</button>
            </form>
        </dialog>

        <script>
            const discardDialog = document.querySelector("#discard-dialog");
            const result = document.querySelector("#result");

            document.querySelector("#discard-button").addEventListener("click", () => {
                discardDialog.returnValue = "";
                discardDialog.showModal();
            });

            discardDialog.addEventListener("close", () => {
                if (discardDialog.returnValue === "discard") {
                    result.textContent = "The draft was discarded.";
                } else if (discardDialog.returnValue === "keep") {
                    result.textContent = "The draft is still open for editing.";
                } else {
                    result.textContent = "The dialog was closed. The draft is unchanged.";
                }
            });
        </script>
    </body>
</html>
```

The example does not connect to a server or permanently delete a file. It demonstrates the dialog interface and reports the selected result on the page. A real application would connect the choice to its own data-saving behavior.

## Exercises

1. In your own words, describe the purpose of the `<dialog>` element.
2. What is the difference between calling `showModal()` and `show()`?
3. What does the `open` attribute do, and why does it not create a modal dialog?
4. Write a dialog with a heading, a short message, and a close button.
5. Add a button outside the dialog that opens it with `showModal()`.
6. Add a close button that calls the dialog's `close()` method.
7. Explain how a modal dialog affects interaction with the rest of the page.
8. What does `aria-labelledby` connect, and which element should its value identify?
9. Write a form with `method="dialog"` and two buttons with different values.
10. Explain what value is stored in `dialog.returnValue` after a form button is activated.
11. Which event fires when a reader presses Escape to dismiss a modal dialog?
12. What does `event.preventDefault()` do in a `cancel` event handler?
13. Write CSS that gives a dialog a border, rounded corners, and a maximum width.
14. Which pseudo-element styles the area behind a modal dialog?
15. Choose between `<dialog>`, `<details>`, and a popover for an important delete confirmation, an FAQ answer, and a small formatting hint. Explain each choice.
16. Find the complete example's `aria-live` region and describe why it is used.

## Coding challenges

### Challenge 1 - Reading preferences

Add a button that opens a modal dialog with a heading, a short description, and a close button. Add a second dialog with `show()` and explain why it is non-modal.

### Challenge 2 - Save or continue editing

Create a dialog containing a form with `method="dialog"`. Add buttons for "Save changes" and "Keep editing" with different values. Display the choice in a page message after the dialog closes.

### Challenge 3 - Confirm a library action

Build a confirmation dialog for removing a book from a reading list. Use clear action labels, a visible cancel option, `aria-labelledby`, and a descriptive message.

### Challenge 4 - Design a welcoming dialog

Style a modal with a custom border, spacing, text colors, and backdrop. Make it fit a narrow viewport and add an obvious keyboard focus style for each button.

### Challenge 5 - Keyboard and dismissal review

Test a modal using only the keyboard. Open it, move between its controls, close it with Escape, and open it again to close with its cancel button. Write down what happens to focus and whether any behavior feels confusing.

## Quick review

- `<dialog>` represents a dialog box in the document.
- `showModal()` opens a modal dialog and puts it above the page.
- `show()` opens a non-modal dialog while leaving the page usable.
- The `open` attribute displays a non-modal dialog from the start.
- `close()` closes a dialog and can set its `returnValue`.
- A form with `method="dialog"` closes its dialog when submitted.
- The `close` event runs after the dialog closes, and the `cancel` event relates to a cancel action such as Escape.
- `::backdrop` styles the layer behind a modal dialog.
- Use dialogs for focused tasks that need the reader's attention, and keep ordinary content in the page.

| [Previous: Build a Thoughtful Blog with Semantic HTML](061-build-a-thoughtful-blog-with-semantic-html.md) | [Next: Reveal Extra Content with Native Disclosures](063-reveal-extra-content-with-native-disclosures.md) |
| --- | ---: |

## References

- [dialog element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog)
