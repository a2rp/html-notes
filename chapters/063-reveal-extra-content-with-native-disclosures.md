| [Previous: Open Focused Dialogs with HTML](062-open-focused-dialogs-with-html.md) | [Next: Write HTML That Reads Clearly](064-write-html-that-reads-clearly.md) |
| --- | ---: |

# 063 - Reveal Extra Content with Native Disclosures

**Main idea:** The `<details>` element lets readers show or hide supporting content. Its first child, `<summary>`, provides the visible control. The browser supplies the interaction, keyboard support, and open or closed state.

**Prerequisites:** Chapters 001 to 062

## What is a disclosure?

A disclosure is a control that reveals additional information when someone activates it. It is useful when the reader may not need every detail at once, such as an FAQ answer, an optional explanation, or extra instructions.

```html
<details>
    <summary>What does this page cover?</summary>
    <p>It explains how to organize a small community garden.</p>
</details>
```

The browser displays the summary while the details are closed. Activating it reveals the paragraph. Activating it again hides the paragraph. This works without JavaScript.

## The roles of `<details>` and `<summary>`

`<details>` contains the whole disclosure. `<summary>` is its visible label and must be the first child of `<details>`. The other content belongs after the summary.

```html
<details>
    <summary>How long is the walk?</summary>
    <p>The loop is about three kilometres and takes around forty minutes.</p>
    <p>Allow more time if you plan to stop at the gardens.</p>
</details>
```

Keep the summary short and specific. Readers should be able to decide whether to open it without guessing what the hidden content contains.

If you leave out `<summary>`, browsers provide a generic label. That label does not tell readers what the content is about, so include a useful summary yourself.

## Start a disclosure open

By default, a details element starts closed. Add the boolean `open` attribute to show its content when the document loads:

```html
<details open>
    <summary>Today's opening hours</summary>
    <p>The reading room is open from 9 a.m. to 5 p.m.</p>
</details>
```

The reader can still close it. Boolean attributes are enabled by their presence, so these are both open:

```html
<details open>
    <summary>Open at the start</summary>
</details>

<details open="open">
    <summary>Also open at the start</summary>
</details>
```

For normal HTML, prefer the short form `open`.

## Make an FAQ with several disclosures

Use a separate `<details>` element for each question. This gives readers control over which answers they want to see.

```html
<section aria-labelledby="visitor-questions">
    <h2 id="visitor-questions">Visitor questions</h2>

    <details>
        <summary>Can I bring my dog?</summary>
        <p>Dogs are welcome on the outdoor paths when kept on a lead.</p>
    </details>

    <details>
        <summary>Is there a place to refill my bottle?</summary>
        <p>A refill station is available beside the visitor desk.</p>
    </details>

    <details>
        <summary>Do I need to book ahead?</summary>
        <p>You can visit without booking. Groups of ten or more should contact us first.</p>
    </details>
</section>
```

Each summary is a built-in control. The browser makes it keyboard operable and communicates whether it is open or closed to assistive technology. Do not replace it with a clickable paragraph or add a redundant `role="button"`.

## Let the browser keep one item open at a time

Give a set of related `<details>` elements the same `name` to make them an exclusive group. Opening one closes the others in that group.

```html
<details name="garden-guide">
    <summary>Prepare the soil</summary>
    <p>Loosen the top layer and remove large stones.</p>
</details>

<details name="garden-guide">
    <summary>Choose the plants</summary>
    <p>Pick plants that suit the sunlight and available space.</p>
</details>

<details name="garden-guide">
    <summary>Water the new bed</summary>
    <p>Water slowly so moisture reaches the roots.</p>
</details>
```

The `name` value groups disclosures that should behave as one accordion. Use a different name for a separate group. This behavior is newer than basic `<details>` support. In browsers that do not support grouping, each disclosure still works, but more than one may stay open. If every answer can be useful at once, leave `name` off.

## Put useful content inside

Details can contain more than a single paragraph. Use headings, lists, links, or other meaningful elements when they help explain the answer.

```html
<details>
    <summary>What should I bring to the repair table?</summary>
    <p>Bring the item you want to fix and any parts you already have.</p>
    <ul>
        <li>A lamp or small household item</li>
        <li>Any replacement parts you have found</li>
        <li>A note describing what stopped working</li>
    </ul>
    <p><a href="safety.html">Read the workshop safety notes</a>.</p>
</details>
```

Do not hide information that every reader needs in order to use the page. Disclosures work best for optional details, not required steps or important warnings that should be immediately visible.

## Style the disclosure with CSS

The elements can be styled like other HTML elements. Use the `[open]` attribute selector to change the appearance when content is revealed.

```html
<details class="answer-card">
    <summary>Where does the trail begin?</summary>
    <p>Start at the stone bridge beside the old water tower.</p>
</details>
```

```css
.answer-card {
    margin-block: 0.75rem;
    border: 1px solid #b8c4bd;
    border-radius: 0.75rem;
    background: #f8f7f1;
}

.answer-card summary {
    padding: 1rem 1.25rem;
    cursor: pointer;
    font-weight: 700;
}

.answer-card p {
    margin: 0;
    padding: 0 1.25rem 1.1rem;
    color: #475b55;
    line-height: 1.6;
}

.answer-card[open] {
    border-color: #38634d;
    background: #eef3e9;
}
```

The selector `.answer-card[open]` applies only while that details element is open. It is useful for changing the border, background, or other visual state.

## Change the disclosure marker

Browsers show a marker beside the summary to indicate that it can be opened. You can adjust its color with the `::marker` pseudo-element:

```css
.answer-card summary::marker {
    color: #bd563b;
}
```

You can hide the browser marker and provide your own visual indicator with a pseudo-element. Keep the native summary behavior intact, and make the open state easy to recognize.

```css
.answer-card summary {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    list-style: none;
}

.answer-card summary::-webkit-details-marker {
    display: none;
}

.answer-card summary::after {
    content: "+";
    color: #bd563b;
    font-size: 1.4rem;
    line-height: 1;
}

.answer-card[open] summary::after {
    content: "-";
}
```

The plus and minus are decorative. The summary remains the actual control, and the browser continues to expose its expanded state.

## Add visible keyboard focus

The summary can be reached with the keyboard. A visible focus style helps readers see which disclosure they are about to open.

```css
.answer-card summary:focus-visible {
    outline: 3px solid #bd563b;
    outline-offset: 3px;
}
```

Try the page without a mouse. Press Tab until a summary receives focus. Press Enter or Space to toggle it. The browser announces the disclosure state to assistive technology.

## Respond to a disclosure changing state

Most disclosures do not need JavaScript. If another part of the page must respond to an open or close action, listen for the `toggle` event.

```html
<details id="map-details">
    <summary>Show the route notes</summary>
    <p>The route follows the canal path north for two kilometres.</p>
</details>
<p id="map-status" aria-live="polite"></p>

<script>
    const mapDetails = document.querySelector("#map-details");
    const mapStatus = document.querySelector("#map-status");

    mapDetails.addEventListener("toggle", () => {
        mapStatus.textContent = mapDetails.open
            ? "Route notes are visible."
            : "Route notes are hidden.";
    });
</script>
```

The `open` property is `true` while the details are open and `false` while they are closed. Use the `toggle` event only when other behavior depends on the change. Do not add JavaScript simply to recreate the browser's built-in disclosure behavior.

## Complete example: a small visitor guide

This page combines an introduction, a group of FAQ disclosures, a default-open item, and a separate accordion group. Save it as an HTML file and open it in a browser.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Willow Yard Visitor Guide</title>
        <style>
            * {
                box-sizing: border-box;
            }

            body {
                max-width: 48rem;
                margin: 0 auto;
                padding: 2rem 1rem;
                background: #f2f0e8;
                color: #20342d;
                font-family: Arial, sans-serif;
                line-height: 1.6;
            }

            h1,
            h2 {
                font-family: Georgia, "Times New Roman", serif;
            }

            details {
                margin-block: 0.75rem;
                border: 1px solid #bdc8bb;
                border-radius: 0.65rem;
                background: #fffdf7;
            }

            details[open] {
                border-color: #52765d;
                background: #edf3e9;
            }

            summary {
                padding: 1rem;
                cursor: pointer;
                font-weight: 700;
            }

            summary::marker {
                color: #bb563a;
            }

            summary:focus-visible {
                outline: 3px solid #bb563a;
                outline-offset: 3px;
            }

            details p,
            details ul {
                margin: 0;
                padding: 0 1rem 1rem 2rem;
            }

            .guide-step {
                padding: 0.25rem 1rem 1rem;
            }

            .guide-step p {
                padding: 0;
            }
        </style>
    </head>
    <body>
        <main>
            <header>
                <p>WILLOW YARD <span aria-hidden="true">/</span> VISITOR GUIDE</p>
                <h1>A little help before you wander</h1>
                <p>Find practical details about visiting the community garden.</p>
            </header>

            <section aria-labelledby="visit-questions">
                <h2 id="visit-questions">Common questions</h2>

                <details open>
                    <summary>When is the garden open?</summary>
                    <p>The main gate is open every day from 8 a.m. until sunset.</p>
                </details>

                <details>
                    <summary>Can I bring a picnic?</summary>
                    <p>Yes. Please take your rubbish with you and leave the growing beds clear.</p>
                </details>

                <details>
                    <summary>Is the path step-free?</summary>
                    <p>The north entrance has a level path. Some smaller paths cross grass and may be uneven after rain.</p>
                </details>
            </section>

            <section aria-labelledby="growing-guide">
                <h2 id="growing-guide">A three-part growing guide</h2>

                <details name="growing-steps">
                    <summary>1. Choose a sunny place</summary>
                    <div class="guide-step">
                        <p>Most vegetables grow best where they receive several hours of direct sunlight.</p>
                    </div>
                </details>

                <details name="growing-steps">
                    <summary>2. Prepare the soil</summary>
                    <div class="guide-step">
                        <p>Remove large stones and mix in mature compost before planting.</p>
                    </div>
                </details>

                <details name="growing-steps">
                    <summary>3. Water gently</summary>
                    <div class="guide-step">
                        <p>Water near the soil so it reaches the roots without washing seeds away.</p>
                    </div>
                </details>
            </section>
        </main>
    </body>
</html>
```

The FAQ items can be open independently. The growing steps use the same `name`, so modern browsers open one step at a time. If grouping is not supported, each step still works as a regular disclosure.

## Common mistakes to avoid

- Putting content before `<summary>` inside `<details>`.
- Writing vague labels such as "More" when the hidden content could be described clearly.
- Making a clickable `<div>` instead of using the native `<summary>` control.
- Hiding essential instructions or urgent warnings in a closed disclosure.
- Adding JavaScript to open and close content that native `<details>` already handles.
- Adding a `name` value when readers should be able to leave several answers open.
- Forgetting that older browsers may not enforce exclusive grouping with the `name` attribute.
- Removing the summary marker without providing another clear open or close indicator.
- Using a very long summary that is difficult to scan on a small screen.

## Exercises

1. Explain the role of `<details>` and the role of `<summary>`.
2. Why must `<summary>` be the first child of `<details>`?
3. Write a disclosure that answers "Where can I park?" with two short paragraphs.
4. Add an `open` attribute to a disclosure and describe how it behaves after the page loads.
5. Create three FAQ items where every answer can be open at once.
6. Add the same `name` to three details elements and explain how the group behaves in a supporting browser.
7. What happens in an older browser that does not support exclusive grouping?
8. Add a list of three items inside a disclosure answer.
9. Style an open details box with a different border color using an attribute selector.
10. Change the summary marker color with CSS.
11. Explain how a keyboard user opens and closes a summary.
12. Why should you avoid using a details element to hide an urgent warning?
13. Write a `toggle` listener that prints whether a details element is open or closed.
14. Describe one case where a disclosure is more appropriate than a modal dialog.
15. Inspect the complete visitor guide and identify which details can open independently and which share a group.

## Coding challenges

### Challenge 1 - Travel FAQ

Create a page with at least six travel questions. Give each disclosure a concise summary and an original answer. Make all answers independently openable.

### Challenge 2 - One-open recipe steps

Create a recipe with at least four steps using details elements with a shared `name`. Explain what older browsers do if they do not support exclusive grouping.

### Challenge 3 - Style a support page

Create a support page with disclosure cards. Style the closed and open states differently, keep the browser marker visible, and add a clear focus outline.

### Challenge 4 - Add a live status

Create one details element and a nearby `aria-live="polite"` message. Use the `toggle` event and the `open` property to announce when the details content is shown or hidden.

### Challenge 5 - Review a disclosure design

Build a small FAQ and test it with a keyboard. Make sure each summary clearly describes its answer, each control has visible focus, and no essential information is hidden.

## Quick review

- `<details>` holds content that readers can show or hide.
- `<summary>` is the visible control and must be the first child.
- A closed details element shows only its summary.
- The `open` attribute displays the content when the page loads.
- Details elements with the same `name` form an exclusive group in supporting browsers.
- CSS can style the element, its marker, and its `[open]` state.
- The browser supplies keyboard interaction and exposes the open state.
- Use JavaScript with the `toggle` event only when other behavior needs to respond.
- Keep required information visible and write specific summaries.

| [Previous: Open Focused Dialogs with HTML](062-open-focused-dialogs-with-html.md) | [Next: Write HTML That Reads Clearly](064-write-html-that-reads-clearly.md) |
| --- | ---: |

## References

- [details element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details)
