| [Previous: Skip Repeated Content with Skip Links](094-skip-repeated-content-with-skip-links.md) | [Next: Use Browser APIs to Add Web Features](096-use-browser-apis-to-add-web-features.md) |
| --- | ---: |

# 095 - Check Color Contrast for Readable Content

**Main idea:** Choose foreground and background colors with enough light-dark difference so text, controls, and important visual details are easier to see.

**Prerequisites:** Chapters 001 to 094

## What color contrast means

Contrast describes the difference in brightness between two colors. For text, compare the text color with the background directly behind it. A bright yellow title on a white card has low contrast even though both colors are vivid. Dark navy text on a pale blue card has more contrast because the colors differ more in brightness.

Hue alone does not tell you whether a pair is readable. Two colors can look different to one person and still have nearly the same brightness. Contrast checks use the relative luminance of each color and express the result as a ratio from `1:1` to `21:1`.

```text
1:1   same brightness, very little contrast
4.5:1 common minimum target for regular text
7:1   stronger text contrast target
21:1  maximum contrast, black against white
```

Use these practical WCAG 2.2 AA targets when checking a page:

| Content | Minimum contrast ratio |
| --- | ---: |
| Regular text and images of text | `4.5:1` |
| Large text | `3:1` |
| Important borders, icons, and visual control states | `3:1` |

For this text rule, large text is at least `24px` regular weight or about `18.66px` bold. The threshold is exact: a measured `4.49:1` does not meet a `4.5:1` target. Aim above the minimum when you can, especially for small, thin, or muted text.

## Start with readable color pairs

Dark text on a light surface and light text on a dark surface are often good starting points. Still check each pair instead of guessing from how saturated or attractive the colors look.

```html
<main>
    <article class="notice">
        <h1>Trail conditions</h1>
        <p>The north path is open today.</p>
        <a href="trails.html">See all trail updates</a>
    </article>
</main>
```

```css
.notice {
    color: #202124;
    background-color: #ffffff;
}

.notice a {
    color: #0645ad;
}
```

The text and link each have a foreground color and a background color. Check both pairs. A link that looks blue may still need another cue, such as an underline, so people do not have to rely on color alone to identify it.

## A low-contrast example and a repair

Muted gray text on a slightly lighter gray surface can be difficult to read, especially at small sizes:

```css
.event-card {
    color: #a5a5a5;
    background-color: #b7b7b7;
}
```

Change one or both colors, then test the new pair. For example, a deep charcoal foreground on a white surface creates a much larger brightness difference:

```css
.event-card {
    color: #252525;
    background-color: #ffffff;
}
```

Do not fix low contrast only by making text bold or larger. Font weight and size can improve practical readability, but they do not make an otherwise failing regular-text color pair pass. Large text has a lower contrast threshold, but it still needs to remain comfortably readable.

## Check each text size correctly

Regular text needs a contrast ratio of at least `4.5:1`. Large text can use `3:1`. For example, a `32px` page title can qualify as large text, while a `16px` paragraph does not.

```html
<section class="report">
    <h1>Monthly report</h1>
    <p>Visitor numbers increased during the spring season.</p>
</section>
```

```css
.report {
    color: #292929;
    background-color: #fff;
}

.report h1 {
    font-size: 2rem;
}

.report p {
    font-size: 1rem;
}
```

Check the title and paragraph against the same surface. Do not use the large-text threshold for a small label just because it is bold. Bold text must be at least about `18.66px` to count as large for this rule.

## Keep links identifiable

Links should have enough contrast against their surrounding background. In a paragraph, also use a non-color cue such as an underline. This helps readers who cannot distinguish the link hue from nearby text.

```html
<p>
    Read the <a href="schedule.html">updated event schedule</a>
    before planning your visit.
</p>
```

```css
a {
    color: #0645ad;
    text-decoration: underline;
    text-underline-offset: 0.15em;
}

a:hover {
    color: #032f73;
}
```

Check default, hover, focus, and visited link colors. A hover color does not help someone navigating by keyboard, and a color change by itself may not make a link's purpose clear.

## Check buttons and form controls

Text inside a button or input still needs readable contrast against its background. A control's visible boundary, icon, or state indicator may also need enough contrast to be recognized against adjacent colors.

```html
<form action="search.html" method="get">
    <label for="place">Search by place</label>
    <input id="place" name="place" type="search">
    <button type="submit">Search</button>
</form>
```

```css
input,
button {
    color: #202124;
    background-color: #ffffff;
    border: 2px solid #4b5563;
}

button {
    color: #ffffff;
    background-color: #174ea6;
}

button:focus-visible,
input:focus-visible {
    outline: 3px solid #111111;
    outline-offset: 3px;
}
```

Check the text, border, and keyboard-focus outline in context. A thin pale border on a pale background may disappear. Make required control states visible without relying on a color change alone.

## Do not communicate meaning with color alone

Color can reinforce a message, but it should not be its only signal. A red field border alone does not explain what needs fixing. Add clear text and, where useful, an icon or another visual treatment.

```html
<label for="email">Email address</label>
<input id="email" name="email" type="email" aria-describedby="email-error">
<p id="email-error">Enter an email address such as name@example.com.</p>
```

```css
#email[aria-describedby="email-error"] {
    border: 2px solid #a61b1b;
}

#email-error {
    color: #8b1111;
    font-weight: 700;
}
```

The visible error explains the problem in words. The border color adds emphasis, and the accessible description connects the message to the input.

Apply the same idea to charts, status labels, calendars, and maps. For example, pair red and green chart bars with direct labels, patterns, or distinct marker shapes.

```html
<ul>
    <li><span class="status status--open">Open:</span> North entrance</li>
    <li><span class="status status--closed">Closed:</span> River bridge</li>
</ul>
```

```css
.status--open {
    color: #145c2e;
}

.status--closed {
    color: #8b1111;
}
```

The words “Open” and “Closed” preserve the meaning even if a reader cannot tell the colors apart.

## Check text on images and gradients

Text over a photograph, video, gradient, or changing background can have different contrast in different areas. A color pair that works over one part of an image might disappear over another part.

```html
<section class="hero">
    <div class="hero__content">
        <h1>Walk the coast</h1>
        <p>Plan a quiet day beside the water.</p>
    </div>
</section>
```

```css
.hero {
    color: #ffffff;
    background-image:
        linear-gradient(rgba(0, 0, 0, 0.72), rgba(0, 0, 0, 0.72)),
        url("coast.jpg");
    background-position: center;
    background-size: cover;
}

.hero__content {
    max-width: 36rem;
    padding: 2rem;
}
```

Test the text against the real image at all responsive sizes. A solid or sufficiently opaque panel behind the text can make the background predictable. Do not assume a dark overlay fixes every image: check the lightest area that can appear behind the text.

## Include placeholders, captions, and small labels

Placeholder text is not a replacement for a label, and it can be hard to read when its contrast is low. Keep a visible `<label>` and check the placeholder separately if you use one.

```html
<label for="city">City</label>
<input id="city" name="city" placeholder="For example, Jaipur">
```

```css
input {
    color: #202124;
    background-color: #ffffff;
}

input::placeholder {
    color: #595959;
    opacity: 1;
}
```

Check captions, helper text, timestamps, navigation labels, and footer text too. Small secondary text is still text. If a detail matters, do not make it nearly invisible just to make the page look subtle.

## Give icons and boundaries enough contrast

Meaningful graphics and user-interface parts need to be distinguishable from the colors next to them. This can include an icon that communicates an action, a chart line needed to understand data, or the visible boundary of a control.

```html
<button class="play-button" type="button" aria-label="Play audio">
    <span aria-hidden="true">▶</span>
</button>
```

```css
.play-button {
    width: 3rem;
    height: 3rem;
    color: #ffffff;
    background-color: #202124;
    border: 2px solid #ffffff;
    border-radius: 50%;
}
```

The accessible name tells assistive technology what the icon button does. The icon and button shape should also be visible against the surrounding surface. Decorative graphics that carry no information do not need to be treated like meaningful controls.

## Use a contrast checker as a helper

A contrast checker can calculate a ratio for a foreground and background color pair. Enter the actual color values used in the page, such as `#202124` and `#ffffff`, and compare the result with the target for that content.

Use a checker to find combinations that need attention, then inspect the page itself:

1. Check every text and background pair, including hover, focus, visited, selected, and error states.
2. Check content placed on images, gradients, transparency, or overlapping surfaces.
3. Check controls and important icons against nearby colors.
4. Zoom in and inspect small, thin, or muted text.
5. Use the page with keyboard focus and with a high-contrast or forced-colors setting where available.
6. Confirm that color is not the only way to understand a link, status, error, or chart.

Automated tools can miss the true background behind transparent elements or text over changing images. Treat a checker as one part of a review, not as proof that the whole page is accessible.

## Understand common exceptions carefully

Some contrast rules have exceptions, including inactive controls, decorative content, and text that is part of a logo. These exceptions do not mean that faint text is a good choice. If a visitor needs information or an action, keep it readable even when an exception might apply.

Never label a control as disabled only by making it low contrast if a person still needs to understand its state. Explain unavailable actions where useful, and ensure active controls remain clearly distinguishable.

## Common mistakes

- Choosing colors by hue alone without checking their brightness difference.
- Checking regular body text against the `3:1` large-text target.
- Assuming bold text always qualifies as large text.
- Checking only the default state and forgetting focus, hover, error, or selected states.
- Putting text over an image without testing its light and dark areas.
- Using red and green alone to show two different results.
- Making helper text and placeholders so faint that people cannot read them.
- Treating a contrast tool result as a complete accessibility review.
- Changing text color but leaving the background unspecified or unpredictable.

## Exercises

1. In your own words, explain what a contrast ratio compares.
2. Which needs the higher minimum ratio: regular text or large text?
3. What is the minimum target for regular text in this chapter?
4. What is the minimum target for large text?
5. A paragraph uses `18px` regular text. Should you check it with the regular-text or large-text target?
6. Why can two vivid colors still have poor contrast?
7. Find the text and background colors in a button's CSS. List both values.
8. Add a visible underline to a text link without changing its HTML.
9. A form error is shown only with a red border. Add a text message that explains the issue.
10. Give a chart two ways to distinguish categories besides color.
11. Name four interactive states whose colors should be checked.
12. Why should text over a photograph be checked across the full image?
13. Add a dark background and a light foreground to a notice component.
14. Explain why placeholder text should not replace a visible label.
15. A color checker reports `4.49:1` for regular text. Does that meet a `4.5:1` target? Explain.
16. Identify one meaningful icon on a page and describe how you would check its contrast.
17. What can an opaque panel behind hero text help control?
18. Find small secondary text on a page and suggest a more readable color pair.
19. Explain why passing one contrast check does not prove the whole page is accessible.
20. Review a page with a keyboard and list the color states you tested.

## Coding challenges

### Challenge 1 - Repair a low-contrast announcement

Create an announcement card with a heading, paragraph, and link. Start with a low-contrast color pair, then choose colors that meet the regular-text target. Keep the link underlined and record the ratios you checked.

### Challenge 2 - Build an accessible status list

Create a list of open, delayed, and closed services. Use color to reinforce each status, but include visible status words so the meaning does not depend on color.

### Challenge 3 - Improve a form error

Create an email field with a visible label. Add an error message, associate it with the field using `aria-describedby`, and style the text and border so each can be seen clearly.

### Challenge 4 - Make a readable image hero

Create a hero with a background image, heading, short paragraph, and link. Add a panel or overlay where needed, then check the text at different viewport sizes and image crops.

### Challenge 5 - Audit a small dashboard

Build a dashboard card with a title, chart legend, status badge, button, and helper text. Check text, control boundaries, focus style, and every state. Make sure the chart and badge remain understandable without color.

## Quick review

- Contrast measures the brightness difference between foreground and background colors.
- Use at least `4.5:1` for regular text and `3:1` for large text.
- Important control boundaries and visual indicators generally need at least `3:1` against adjacent colors.
- Check actual CSS colors and every interactive state.
- Test text over images and transparent surfaces in context.
- Use words, shapes, underlines, or patterns so color is not the only cue.
- Contrast checkers help find issues, but a page still needs a visual and interaction review.

| [Previous: Skip Repeated Content with Skip Links](094-skip-repeated-content-with-skip-links.md) | [Next: Use Browser APIs to Add Web Features](096-use-browser-apis-to-add-web-features.md) |
| --- | ---: |

## References

- [Color contrast](https://developer.mozilla.org/en-US/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable/Color_contrast)
