| [Previous: Connect Pages with Clear HTML Links](020-connect-pages-with-clear-html-links.md) | [Next: Jump to the Right Place with Page Bookmarks](022-jump-to-the-right-place-with-page-bookmarks.md) |
| --- | ---: |

# 021 - Give Links Clear Colors for Every State

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 020

**Core idea:** CSS can give links different colors and visual cues when they are unvisited, visited, hovered, focused, or active. Style each state so links stay easy to recognize and use.

## What you will learn

- Recognize the common visual states of a link.
- Use the `:link`, `:visited`, `:hover`, `:focus-visible`, and `:active` pseudo-classes.
- Write state rules in a useful order.
- Change link color, underline, outline, and background.
- Keep links visible against their backgrounds and distinguishable from regular text.
- Style an anchor to look like a button while keeping it a link.
- Understand why a browser may limit some styles for visited links.
- Practice with exercises and a coding challenge.

## Links have more than one state

A link can look different depending on what a visitor has done:

| State | What it means |
| --- | --- |
| Unvisited | The visitor has not opened this destination in their browser history. |
| Visited | The visitor has opened this destination before. |
| Hover | A mouse or other pointer is over the link. |
| Focus | The link is selected for keyboard interaction or another focus action. |
| Active | The visitor is currently activating the link. |

Browsers commonly give unvisited links a blue color, visited links a purple color, and active links a red color. The exact colors and appearance can vary by browser, settings, and the page's CSS.

HTML creates the link. CSS pseudo-classes select a link based on its current state. A pseudo-class begins with a colon and does not change the link's destination.

## Style an unvisited link with `:link`

The `:link` pseudo-class selects an anchor that has an `href` and has not been visited:

~~~html
<style>
    a:link {
        color: #174f75;
    }
</style>

<p><a href="walks/fern-gully.html">Explore Fern Gully</a></p>
~~~

The CSS selector is `a:link`. It means an unvisited link. The link text remains the visible and understandable name of the destination.

You can set the default appearance for all anchors first, then add state rules for differences:

~~~css
a {
    text-underline-offset: 0.18em;
}

a:link {
    color: #174f75;
}
~~~

Keeping an underline or another clear visual clue helps visitors tell links from ordinary text.

## Change the color of a visited link

The `:visited` pseudo-class selects a link that the browser considers previously visited:

~~~html
<style>
    a:link {
        color: #174f75;
    }

    a:visited {
        color: #704273;
    }
</style>

<p><a href="field-notes.html">Read the field notes</a></p>
~~~

The same link may appear in a different color after the visitor opens it. Visited state depends on that browser profile's history, so it may look different for different people. This is expected.

Browsers limit the CSS properties that can change for visited links to protect browsing history. Use `:visited` for simple color differences and do not make the page depend on scripts being able to inspect a visitor's history.

You can style unvisited and visited links together when they should share a color:

~~~css
a:link,
a:visited {
    color: #174f75;
}
~~~

These two selectors are separate parts of one selector list. The declaration applies to either state.

## Add a hover state

The `:hover` pseudo-class applies while a pointer rests over a link:

~~~css
a:hover {
    color: #9b3d26;
    text-decoration-thickness: 0.14em;
}
~~~

A hover effect can add feedback, but it should not be the only way to discover that a link is interactive. Touchscreens do not have a normal hover action, and keyboard users need a focus style.

You can add a background to a hovered link. Keep enough contrast between the text and the background:

~~~css
a:hover {
    background-color: #fff0be;
    color: #71311e;
}
~~~

Avoid a color combination that makes the link disappear into nearby text or the page background.

## Show keyboard focus with `:focus-visible`

Visitors can move through links with the Tab key. The focused link needs a visible indicator so the visitor can see where they are:

~~~css
a:focus-visible {
    outline: 3px solid #c24c2b;
    outline-offset: 4px;
}
~~~

Do not remove the browser's focus outline unless you replace it with another clear focus style. A hover effect does not replace a focus indicator because keyboard navigation does not hover over a link.

This example combines a focus outline with an underline:

~~~css
a:focus-visible {
    border-radius: 2px;
    outline: 3px solid #c24c2b;
    outline-offset: 4px;
    text-decoration-thickness: 0.15em;
}
~~~

Try it by refreshing a page and pressing Tab. Press Shift+Tab to move focus in the opposite direction.

## Style the active state

The `:active` pseudo-class applies while a visitor is pressing or activating a link:

~~~css
a:active {
    color: #762c18;
    background-color: #f8d28c;
}
~~~

This state is brief. It can make the interface feel responsive, but it should not be the only signal that an action happened.

## Put link state rules in a useful order

When several rules set the same property, later rules can override earlier rules. A useful order for link states is:

1. `:link`
2. `:visited`
3. `:hover`
4. `:focus-visible`
5. `:active`

~~~css
a:link {
    color: #174f75;
}

a:visited {
    color: #704273;
}

a:hover {
    color: #9b3d26;
}

a:focus-visible {
    outline: 3px solid #c24c2b;
    outline-offset: 4px;
}

a:active {
    color: #762c18;
}
~~~

This order lets a hover or active color take priority over the earlier link color. The focus rule adds an outline, so its focus indicator stays visible when the link is hovered or activated.

## Build a complete set of link styles

Here is a larger example for a fictional trail guide. It styles all five states and keeps underlines as a reliable link cue:

~~~html
<style>
    a {
        text-decoration-line: underline;
        text-underline-offset: 0.2em;
    }

    a:link {
        color: #164e63;
    }

    a:visited {
        color: #65417b;
    }

    a:hover {
        color: #8c351f;
        text-decoration-thickness: 0.16em;
    }

    a:focus-visible {
        border-radius: 2px;
        outline: 3px solid #a83222;
        outline-offset: 4px;
    }

    a:active {
        color: #652314;
    }
</style>

<p>
    Before leaving, read the
    <a href="trail-conditions.html">trail conditions</a>.
</p>
~~~

Each state has a purpose. A visitor should still be able to identify the link if they do not notice a color change.

## Link buttons are still links

An anchor can look like a button when its job is to navigate to a destination. Its HTML meaning stays the same:

~~~html
<style>
    .route-link {
        display: inline-block;
        padding: 0.7rem 1rem;
        border: 2px solid #164e63;
        border-radius: 0.5rem;
        background-color: #164e63;
        color: white;
        font-weight: 700;
        text-decoration: none;
    }

    .route-link:hover {
        border-color: #8c351f;
        background-color: #8c351f;
        color: white;
    }

    .route-link:focus-visible {
        outline: 3px solid #a83222;
        outline-offset: 4px;
    }

    .route-link:active {
        background-color: #652314;
    }
</style>

<a class="route-link" href="walks/waterfall-path.html">
    View the Waterfall Path
</a>
~~~

This anchor moves the visitor to another page, so it is a link even though it looks like a button. Use a real `<button>` for an action on the current page, such as opening a menu.

## Keep link colors readable

Color is one part of a link's appearance. Check all of these things:

- Text has enough contrast against its background.
- Link text remains distinguishable from surrounding paragraph text.
- Underlines or another visual cue make links recognizable without color alone.
- Hover and focus states are both visible.
- The focus outline is not hidden by nearby content.
- A button-shaped link has readable text and a visible boundary.

This example has weak contrast because a pale link sits on a pale background:

~~~css
/* Hard to read on a white page. */
a {
    color: #d8d8d8;
}
~~~

Choose a darker link color for the same white background:

~~~css
a {
    color: #174f75;
}
~~~

Do not communicate an important status with color alone. Link text should still explain what the destination is.

## Debug link styles

If a link does not look the way you expect, check the selector and rule order:

1. Confirm the element is an anchor with an `href`.
2. Check that the pseudo-class starts with a colon, such as `a:hover`.
3. Confirm that another CSS rule later in the stylesheet is not overriding the color.
4. Use Tab to check `:focus-visible` instead of testing only with a mouse.
5. Remember that `:visited` depends on the current browser's history.
6. Check text and background colors for readability.

This selector does not select a hover state because the colon is missing:

~~~css
/* Incorrect pseudo-class selector. */
a hover {
    color: orange;
}

/* Correct pseudo-class selector. */
a:hover {
    color: orange;
}
~~~

The first selector looks for an element named `hover` inside an anchor. The second selects an anchor while it is hovered.

## Exercises

### Exercise 1 - Name the link states

Match each pseudo-class with its state: `:visited`, `:active`, `:link`, `:hover`, and `:focus-visible`.

1. A visitor presses Tab to select a link.
2. The pointer is over a link.
3. The destination has already been opened in the current browser history.
4. The visitor is pressing the link.
5. The destination has not yet been visited.

### Exercise 2 - Style an unvisited link

Write a CSS rule that gives `a:link` a color of `#205b68`.

### Exercise 3 - Style a visited link

Write a CSS rule that gives `a:visited` a color of `#684a78`. Explain why this link might look different on two computers.

### Exercise 4 - Add hover feedback

Create an `a:hover` rule that changes the text color and makes its underline thicker. Keep the link easy to recognize.

### Exercise 5 - Give keyboard users a focus style

Write a `:focus-visible` rule with a visible outline and an outline offset. Then describe how to test it without a mouse.

### Exercise 6 - Add an active color

Write an `a:active` rule with a darker text color and a pale background color.

### Exercise 7 - Put the rules in order

Reorder these selectors so the link states are declared in a useful sequence:

~~~css
a:active { color: #641f18; }
a:hover { color: #9b3d26; }
a:link { color: #174f75; }
a:focus-visible { outline: 3px solid #c24c2b; }
a:visited { color: #704273; }
~~~

### Exercise 8 - Fix a selector

Correct the CSS selector so it applies while a link is hovered:

~~~css
a hover {
    color: tomato;
}
~~~

### Exercise 9 - Preserve link identity

An author removes the underline from every link and changes its color only slightly from the surrounding paragraph. Name two ways to make links easier to recognize.

### Exercise 10 - Check a contrast choice

Would `#dedede` be easy to read as a link on a white background? Suggest a darker color and state which CSS property it would set.

### Exercise 11 - Keep focus visible

Explain why a hover style is not enough for keyboard visitors. Write a `:focus-visible` rule that adds an outline.

### Exercise 12 - Remember visited-style limits

Why should a page avoid depending on JavaScript to discover which links a visitor has visited? What kind of simple change can `a:visited` provide?

### Exercise 13 - Style a destination link as a button

Write an anchor to `plans/weekend-walk.html` with the class `action-link`. Add a CSS rule that gives it a background, padding, and visible focus outline.

### Exercise 14 - Distinguish a link from a button

Choose an anchor or a button for each item and explain your choice:

1. Open the route details page.
2. Open a filter panel without leaving the page.
3. Jump to the `#safety` section.

### Exercise 15 - Review a complete state set

Write styles for unvisited, visited, hover, focus-visible, and active states. Keep the link underlined in its resting state and make sure focus is visible.

## Coding challenge - Design a link-state trail directory

Create a one-page trail directory for a fictional place called **Mosslight Reserve**. Give links a clear and consistent appearance in each interaction state.

Include:

- A page heading and a short original introduction.
- At least four links to different trail descriptions.
- One set of on-page navigation links that jump to sections with matching IDs.
- A clear visual style for unvisited and visited links.
- A hover style that works with a pointer.
- A keyboard focus style that is easy to see.
- An active style for the moment a link is activated.
- Underlines or another clear cue so links do not rely on color alone.
- At least one anchor styled like a button that still navigates to a page.

Use your own palette and write link labels that name the destination. Check the color combinations on their actual backgrounds. Test the page with both a mouse and the Tab key. Remember that visited link appearance depends on each browser's own history.

## Quick self-check

1. What does `a:link` select?
2. What does `a:visited` select?
3. Which pseudo-class responds to a pointer hovering over a link?
4. Which pseudo-class can show keyboard focus?
5. When does `:active` apply?
6. Why should hover styling not be the only link feedback?
7. Why do browsers limit the styles of visited links?
8. What should remain visible if you remove a link underline?
9. Does styling an anchor to look like a button change it into a button element?
10. How can you check whether a focus outline is visible?

## Summary

- Link states describe whether a link is unvisited, visited, hovered, focused, or active.
- CSS pseudo-classes select links in those states.
- Use `:link`, `:visited`, `:hover`, `:focus-visible`, and `:active` for their corresponding states.
- A useful order is `:link`, `:visited`, `:hover`, `:focus-visible`, and `:active`.
- A visited color can depend on the visitor's browser history, and browsers restrict visited styles for privacy.
- Keep links readable, visibly distinct from ordinary text, and easy to use with a keyboard.
- An anchor styled like a button is still a link. Use a button for an action on the current page.

| [Previous: Connect Pages with Clear HTML Links](020-connect-pages-with-clear-html-links.md) | [Next: Jump to the Right Place with Page Bookmarks](022-jump-to-the-right-place-with-page-bookmarks.md) |
| --- | ---: |

## References

- [CSS pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)
