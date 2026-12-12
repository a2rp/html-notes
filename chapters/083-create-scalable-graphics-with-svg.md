| [Previous: Draw Pictures with HTML Canvas](082-draw-pictures-with-html-canvas.md) | [Next: Add Audio and Video to a Web Page](084-add-audio-and-video-to-a-web-page.md) |
| --- | ---: |

# 083 - Create Scalable Graphics with SVG

**Main idea:** SVG describes vector shapes as elements. Add an `<svg>` drawing area to HTML, then use shapes, paths, text, and styles to create graphics that stay sharp when resized.

**Prerequisites:** Chapters 001 to 082

## What SVG is

SVG stands for Scalable Vector Graphics. An SVG stores instructions for drawing shapes rather than a fixed grid of colored pixels. A browser can resize a vector graphic while keeping its edges crisp.

SVG is useful for icons, diagrams, logos, simple illustrations, and charts. It works with HTML, CSS, and JavaScript. Use normal HTML for page headings and paragraphs, even if they sit next to an SVG illustration.

## Add an SVG drawing area

The `<svg>` element creates a coordinate space for SVG content. Set `width` and `height` to choose its displayed size, and `viewBox` to define the coordinates used by its shapes:

```html
<svg width="320" height="180" viewBox="0 0 320 180">
    <rect x="0" y="0" width="320" height="180" fill="#e8f3ef" />
    <circle cx="250" cy="48" r="24" fill="#e7a84b" />
</svg>
```

The viewBox values are `min-x min-y width height`. Here drawing coordinates begin at `(0, 0)` and cover 320 units across by 180 units down. The circle's center is at `(250, 48)` and its radius is 24.

You can choose viewBox units that are different from the displayed pixel size. For example, this drawing uses a 100 by 100 coordinate system and displays at 200 by 200 pixels:

```html
<svg width="200" height="200" viewBox="0 0 100 100">
    <circle cx="50" cy="50" r="35" fill="tomato" />
</svg>
```

Because the viewBox has the same proportions as the display area, the circle remains circular. If the proportions differ, the browser may leave extra space to preserve the shape proportions.

## Draw rectangles and rounded rectangles

Use `<rect>` for a rectangle. `x` and `y` set its top-left point, and `width` and `height` set its dimensions:

```html
<svg width="340" height="150" viewBox="0 0 340 150">
    <rect x="20" y="20" width="130" height="90" fill="#406a5a" />
    <rect x="180" y="20" width="130" height="90" rx="18" fill="#d97955" />
</svg>
```

The `rx` attribute rounds the corners. `ry` can set the vertical corner radius separately:

```html
<svg width="220" height="120" viewBox="0 0 220 120">
    <rect x="20" y="20" width="180" height="80" rx="12" ry="12" fill="#e9c46a" />
</svg>
```

## Draw circles and ellipses

Use `<circle>` with a center (`cx`, `cy`) and radius (`r`):

```html
<svg width="180" height="140" viewBox="0 0 180 140">
    <circle cx="90" cy="70" r="48" fill="#8ab17d" stroke="#24463b" stroke-width="5" />
</svg>
```

The `fill` attribute paints the inside. `stroke` paints the outline, and `stroke-width` controls its thickness.

An `<ellipse>` has separate horizontal and vertical radii:

```html
<svg width="240" height="140" viewBox="0 0 240 140">
    <ellipse cx="120" cy="70" rx="95" ry="48" fill="#b8d8d0" stroke="#365e58" stroke-width="4" />
</svg>
```

If `rx` and `ry` are equal, the ellipse is a circle. Different values make it wider or taller.

## Draw lines and connected points

Use `<line>` for a straight line between two points:

```html
<svg width="260" height="120" viewBox="0 0 260 120">
    <line x1="20" y1="90" x2="240" y2="30" stroke="#283d3b" stroke-width="6" />
</svg>
```

For several straight segments, use `<polyline>`. Its points are not automatically connected back to the beginning:

```html
<svg width="260" height="140" viewBox="0 0 260 140">
    <polyline points="20,110 75,35 130,90 190,25 240,70"
              fill="none"
              stroke="#5b4b8a"
              stroke-width="5"
              stroke-linecap="round"
              stroke-linejoin="round" />
</svg>
```

`stroke-linecap` shapes the ends of line segments. `stroke-linejoin` shapes corners where the segments meet. Use `<polygon>` when the last point should connect back to the first:

```html
<svg width="220" height="180" viewBox="0 0 220 180">
    <polygon points="110,15 135,75 200,80 150,122 165,170 110,140 55,170 70,122 20,80 85,75"
             fill="#e9c46a"
             stroke="#6b4f3a"
             stroke-width="4" />
</svg>
```

The points make a star shape. The polygon closes itself, so you do not have to repeat its first coordinate at the end.

## Draw a custom shape with `<path>`

Paths describe lines and curves using commands in the `d` attribute. Uppercase commands use absolute coordinates, while lowercase commands use relative coordinates from the current point.

This path makes a simple hill shape:

```html
<svg width="360" height="180" viewBox="0 0 360 180">
    <path d="M 10 150 C 75 40, 125 40, 180 125 S 285 180, 350 70 L 350 170 L 10 170 Z"
          fill="#6b8f71"
          stroke="#355e50"
          stroke-width="4" />
</svg>
```

Common path commands include:

- `M x y` moves to a point without drawing.
- `L x y` draws a straight line to a point.
- `H x` draws a horizontal line, and `V y` draws a vertical line.
- `C` draws a cubic curve using two control points and an end point.
- `Q` draws a quadratic curve using one control point and an end point.
- `Z` closes the path by connecting to its starting point.

Begin by understanding `M`, `L`, and `Z`. Curves become easier after you can read the path's points and see how each command changes the outline.

An outlined path can have no fill:

```html
<svg width="240" height="140" viewBox="0 0 240 140">
    <path d="M 20 110 Q 120 5 220 110"
          fill="none"
          stroke="#bd5d38"
          stroke-width="8"
          stroke-linecap="round" />
</svg>
```

## Add text to an SVG

Use `<text>` to place text at a coordinate. The `x` and `y` values position the text baseline:

```html
<svg width="360" height="100" viewBox="0 0 360 100">
    <text x="20" y="58" font-size="30" fill="#24463b">Reedbank Reserve</text>
</svg>
```

Text inside SVG can scale with the artwork. Keep important page copy in HTML, where it works naturally with page structure, selection, translation, and search.

You can put more than one line in separate `<text>` elements:

```html
<svg width="320" height="110" viewBox="0 0 320 110">
    <text x="16" y="42" font-size="24" fill="#183a37">Field notes</text>
    <text x="16" y="78" font-size="16" fill="#4a6259">A quiet place to look and listen</text>
</svg>
```

## Reuse colors and shapes

Use `<g>` to group shapes. A fill or stroke set on the group can be inherited by its child shapes:

```html
<svg width="300" height="170" viewBox="0 0 300 170">
    <g fill="#e7a84b" stroke="#6b4f3a" stroke-width="3">
        <circle cx="70" cy="70" r="30" />
        <circle cx="150" cy="70" r="30" />
        <circle cx="230" cy="70" r="30" />
    </g>
</svg>
```

You can also use a `<defs>` section to define a gradient and refer to it by ID:

```html
<svg width="300" height="180" viewBox="0 0 300 180">
    <defs>
        <linearGradient id="morning-glow" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stop-color="#f4a261" />
            <stop offset="100%" stop-color="#f6e7b4" />
        </linearGradient>
    </defs>

    <rect x="10" y="10" width="280" height="160" rx="18" fill="url(#morning-glow)" />
</svg>
```

The `id` on the gradient must be unique in the page. `url(#morning-glow)` refers to that definition and uses it as the rectangle's fill.

## Keep an SVG responsive

The `viewBox` defines the graphic's internal coordinate system. CSS can control its displayed width while preserving its shape:

```html
<svg class="reserve-mark" viewBox="0 0 240 160" role="img" aria-labelledby="mark-title mark-description">
    <title id="mark-title">Reedbank Reserve mark</title>
    <desc id="mark-description">A gold sun rises behind two green hills.</desc>
    <circle cx="180" cy="42" r="24" fill="#e7a84b" />
    <path d="M 8 130 L 78 58 L 142 130 Z" fill="#73956f" />
    <path d="M 76 142 L 154 78 L 232 142 Z" fill="#355e50" />
</svg>
```

```css
.reserve-mark {
    display: block;
    width: min(100%, 30rem);
    height: auto;
}
```

The CSS width can shrink with its container. `height: auto` preserves the aspect ratio described by the viewBox. SVG can also be sized with `width` and `height` attributes.

## Add a description for assistive technology

When an SVG communicates information, give it an accessible name and description. The `<title>` supplies a short name; `<desc>` can give a longer explanation. `aria-labelledby` connects them to the SVG:

```html
<svg viewBox="0 0 240 120" role="img" aria-labelledby="chart-title chart-description">
    <title id="chart-title">Weekly visitor totals</title>
    <desc id="chart-description">Visitor totals rose from 18 on Monday to 31 on Friday.</desc>
    <!-- Add the chart shapes here. -->
</svg>
```

For complex graphics such as charts, also provide the important values in nearby HTML text or a table. For a decorative SVG beside an equivalent heading or label, mark the SVG as hidden from assistive technology:

```html
<h2>
    <svg aria-hidden="true" viewBox="0 0 24 24" width="24" height="24">
        <circle cx="12" cy="12" r="9" fill="currentColor" />
    </svg>
    Walk details
</h2>
```

The heading already says what the section is, so the decorative circle does not need another spoken description.

## Use an SVG file in an image element

An SVG can live in its own `.svg` file and be used like another image:

```html
<img src="images/reedbank-mark.svg" alt="Sunrise over two green hills">
```

Use an `alt` description when the image communicates information. Use an empty `alt` value for a purely decorative image. Inline SVG is useful when you need to style or update individual shapes from the page. An external SVG in an `<img>` is convenient when you only need to display the complete image.

A standalone SVG file has an SVG root and can include the XML namespace:

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 160 100">
    <rect width="160" height="100" rx="12" fill="#dcebe3" />
    <circle cx="120" cy="28" r="16" fill="#e7a84b" />
    <path d="M 0 82 L 48 40 L 92 82 Z" fill="#73956f" />
    <path d="M 54 88 L 104 52 L 160 88 Z" fill="#355e50" />
</svg>
```

When SVG is inline in an HTML document, the browser already knows the SVG namespace from the `<svg>` element. A standalone `.svg` document includes `xmlns` on its root element.

## Choose SVG or canvas

| Need | SVG | Canvas |
| --- | --- | --- |
| A logo or icon that must stay sharp at different sizes | A strong fit | Possible, but bitmap scaling can blur |
| A small diagram with individual shapes | A strong fit because each shape is an element | Possible, but the drawing commands do not remain as shape elements |
| A large animated scene with many rapidly changing pixels | Possible, depending on complexity | Often a better fit |
| Text that should be selectable in the drawing | SVG text can remain part of the document | Canvas text becomes pixels |
| Update one shape by changing its attributes | Change that SVG element | Usually redraw the relevant canvas pixels |
| Interactive shapes | Elements can receive normal event handlers | Events can be handled on the canvas, but code must work out which drawn region was selected |

Both tools can create graphics. Pick the one that makes the drawing and its interactions easiest to understand and maintain.

## Common mistakes

- Forgetting the `viewBox`, then wondering why coordinates are hard to scale.
- Setting a `viewBox` that does not include the shapes' coordinates.
- Mixing up circle center values (`cx`, `cy`) with rectangle position values (`x`, `y`).
- Using `fill` when an outline was intended, or `stroke` when a filled shape was intended.
- Forgetting to set `fill="none"` for an unfilled line or outline path.
- Reusing an ID for more than one gradient or title in the same page.
- Writing a path without understanding where its `M`, `L`, curve, and `Z` commands go.
- Putting important page text only inside an SVG graphic.
- Leaving an informative SVG without a name, description, or equivalent text.
- Choosing canvas for a small icon that would be easier to describe as SVG elements.

## Exercises

1. What does SVG stand for, and what makes its graphics scale cleanly?
2. Create an SVG with a width of 300, a height of 160, and a matching viewBox.
3. In `viewBox="0 0 100 50"`, what is the width and height of the drawing coordinate space?
4. Draw a rectangle at `(12, 18)` that is 90 units wide and 50 units tall.
5. Add rounded corners to a rectangle with `rx`.
6. Draw a circle centered at `(60, 60)` with a radius of 25.
7. Use an ellipse with different horizontal and vertical radii.
8. Write a line from `(10, 90)` to `(180, 20)` with a visible stroke.
9. Describe the difference between a `<polyline>` and a `<polygon>`.
10. Draw a triangle using three points and a polygon.
11. Explain the purpose of `M`, `L`, and `Z` path commands.
12. Write a path for a filled hill using move, line, and close commands.
13. Add a short text label to an SVG and keep the main page heading in HTML.
14. Explain how `viewBox` and CSS width work together when an SVG is resized.
15. Add a `<title>` and `<desc>` to an informative SVG and connect them with `aria-labelledby`.
16. Explain when an SVG can be marked `aria-hidden="true"`.
17. Give one example where SVG is a better fit than canvas and one where canvas may be a better fit.
18. Write an `<img>` element that displays a separate SVG file with useful alternative text.
19. Explain why a chart drawn with SVG still needs its important values available as text or a table.
20. Fix an SVG path that should have an outline only but is currently filled.

## Coding challenges

### Challenge 1 - Reedbank emblem

Create an original nature reserve emblem with a sun, two hills, and a small bird. Use at least three SVG shape types, set a viewBox, and include a title and description.

### Challenge 2 - Trail direction sign

Draw a sign with a rounded rectangle, a path that forms an arrow, and an SVG text label. Use `stroke-linecap` and `stroke-linejoin` to make the arrow look neat.

### Challenge 3 - Sunrise gradient card

Use `<defs>` and a linear gradient to create a background. Add a circle and layered hills. Give every SVG ID a unique name and include a description of the complete scene.

### Challenge 4 - Accessible sightings chart

Draw a three-day bird sightings chart with SVG rectangles and labels. Add an accessible title and description, then include the exact values in an HTML table below it.

### Challenge 5 - Responsive field guide icon

Create a simple field guide icon using a 100 by 100 viewBox. Display it at two different CSS widths while keeping its proportions. Explain what would happen if its rendered height were stretched independently.

## Quick review

- SVG stores vector drawing instructions as elements, so it can scale cleanly.
- `<svg>` creates a drawing area and `viewBox` sets its internal coordinates.
- Use elements such as `<rect>`, `<circle>`, `<ellipse>`, `<line>`, `<polyline>`, `<polygon>`, `<path>`, and `<text>` to build a graphic.
- `fill` paints a shape, and `stroke` paints its outline.
- `<g>` groups related elements. `<defs>` stores reusable graphics such as gradients.
- Add a `<title>` and `<desc>` for an informative SVG and provide text for complex data.
- Use a separate SVG file in `<img>` when you only need to display it; use inline SVG when you need to work with individual shapes.
- SVG and canvas solve related drawing problems, but they keep graphics in different forms.

| [Previous: Draw Pictures with HTML Canvas](082-draw-pictures-with-html-canvas.md) | [Next: Add Audio and Video to a Web Page](084-add-audio-and-video-to-a-web-page.md) |
| --- | ---: |

## References

- [SVG tutorial](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial)
