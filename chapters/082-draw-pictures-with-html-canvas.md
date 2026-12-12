| [Previous: Reserve a Place on a Guided Bird Walk](081-reserve-a-place-on-a-guided-bird-walk.md) | [Next: Create Scalable Graphics with SVG](083-create-scalable-graphics-with-svg.md) |
| --- | ---: |

# 082 - Draw Pictures with HTML Canvas

**Main idea:** The `<canvas>` element creates a drawing area. JavaScript uses a drawing context to draw shapes, lines, colors, and text into its bitmap.

**Prerequisites:** Chapters 001 to 081

## What canvas is for

Canvas is a drawable bitmap inside a web page. HTML creates the drawing area, and JavaScript paints into it. Canvas can help with illustrations, charts, visual experiments, and game scenes.

Canvas does not replace ordinary HTML. Use headings for headings, paragraphs for text, and tables for data. Text drawn inside canvas is part of an image, so it cannot be selected, searched, translated, or understood in the same way as HTML text.

## Create a canvas element

The `width` and `height` attributes set the bitmap's drawing dimensions. This example creates an area that is 400 drawing units wide and 240 units tall:

```html
<canvas id="sketch" width="400" height="240">
    A simple sketch area. A description of the finished drawing goes here.
</canvas>
```

The browser's default canvas size is 300 by 150 if these attributes are omitted. Set both dimensions explicitly so the drawing has a predictable coordinate space. The content inside the element is fallback content for a browser or tool that cannot display the canvas. Describe the same purpose or information there.

The attributes define the bitmap size. CSS can change how large that bitmap appears on the page, but stretching it to a different shape can make the drawing blurry or distorted. For beginner examples, keep the displayed dimensions proportional to the `width` and `height` attributes.

## Get a 2D drawing context

The canvas element gives JavaScript a surface to draw on. Call `getContext("2d")` to get the 2D drawing tools:

```html
<canvas id="sketch" width="400" height="240">
    A blank sketch area.
</canvas>

<script>
    const canvas = document.querySelector("#sketch");
    const context = canvas.getContext("2d");

    if (context) {
        context.fillStyle = "darkslateblue";
        context.fillRect(20, 20, 120, 80);
    }
</script>
```

The first coordinate is horizontal and the second is vertical. The top-left of the canvas is `(0, 0)`. Moving right increases `x`; moving down increases `y`. `fillRect(x, y, width, height)` paints a rectangle from that starting point.

The context may be unavailable, so checking it before drawing avoids using a missing value. A page script can also go in a JavaScript file, but this first example keeps the markup and its drawing together.

## Draw and clear rectangles

`fillStyle` sets the fill used by future shapes. `strokeStyle` sets the outline color, and `lineWidth` sets the outline thickness:

```js
context.fillStyle = "#d9b76e";
context.fillRect(24, 24, 140, 90);

context.strokeStyle = "#293241";
context.lineWidth = 4;
context.strokeRect(190, 24, 140, 90);
```

The first rectangle is filled. The second has an outline and no fill. These are separate drawing commands, so each can use different settings.

`clearRect` erases a rectangular part of the bitmap:

```js
context.clearRect(0, 0, canvas.width, canvas.height);
```

This clears the entire canvas. It does not remove the canvas element from the page. To draw a fresh frame, clear the old pixels and then run the drawing commands again.

## Build a line with a path

Paths describe connected points and shapes. Start a new path with `beginPath`, move to a starting point, add line segments, and finish by drawing or filling it:

```js
context.beginPath();
context.moveTo(30, 170);
context.lineTo(120, 50);
context.lineTo(210, 170);
context.closePath();
context.fillStyle = "seagreen";
context.fill();
```

`moveTo` moves the drawing position without drawing a line. `lineTo` adds a line from the current point. `closePath` connects the last point to the first. `fill` paints the enclosed area.

To draw only the outline, use `stroke`:

```js
context.beginPath();
context.moveTo(30, 170);
context.lineTo(120, 50);
context.lineTo(210, 170);
context.closePath();
context.strokeStyle = "#24463b";
context.lineWidth = 5;
context.stroke();
```

Call `beginPath` before creating each separate shape. Otherwise, new points may join a previous path in unexpected ways.

## Draw a circle or part of a circle

Use `arc` to add a circular section to the current path. Its first two values are the center coordinates, the third is the radius, and the last two are the start and end angles in radians:

```js
context.beginPath();
context.arc(200, 120, 50, 0, 2 * Math.PI);
context.fillStyle = "#f2c14e";
context.fill();
```

The angle `2 * Math.PI` makes a full circle. Change the final angle to draw only part of a circle:

```js
context.beginPath();
context.arc(200, 120, 50, 0, Math.PI);
context.strokeStyle = "#513c2c";
context.lineWidth = 6;
context.stroke();
```

This draws a half-circle outline. The order of the angles and the optional direction argument determine which part is drawn.

## Write text on a canvas

Set the font before drawing text. `fillText` draws filled letters, while `strokeText` draws their outline:

```js
context.font = "24px sans-serif";
context.fillStyle = "#183a37";
context.fillText("Morning field notes", 24, 42);

context.font = "18px sans-serif";
context.strokeStyle = "#183a37";
context.strokeText("Look up and listen", 24, 78);
```

The text coordinates identify the baseline near the bottom of the letters. This is useful for drawing a small visual label, but important page text should remain in HTML so people can select and use it.

## Fill a shape with a gradient

A gradient changes color across a drawing area. Create one, add color stops, then use it as a fill style:

```js
const sky = context.createLinearGradient(0, 0, 0, canvas.height);
sky.addColorStop(0, "#8ecae6");
sky.addColorStop(1, "#f7e8a4");

context.fillStyle = sky;
context.fillRect(0, 0, canvas.width, canvas.height);
```

The four coordinates define the gradient's start and end points. This gradient starts at the top and moves vertically to the bottom. Color stop positions are between 0 and 1.

Add another stop to create a more gradual color transition:

```js
const dusk = context.createLinearGradient(0, 0, canvas.width, 0);
dusk.addColorStop(0, "#192a51");
dusk.addColorStop(0.5, "#735d78");
dusk.addColorStop(1, "#f2a65a");

context.fillStyle = dusk;
context.fillRect(0, 0, canvas.width, canvas.height);
```

This gradient runs horizontally because its starting and ending `x` values differ.

## Draw an image

An image must be available before the drawing command uses it. Keep an ordinary HTML image and meaningful text on the page, then draw the image after it loads:

```html
<img id="pond-photo" src="images/pond.jpg" alt="A pond at the edge of a woodland">

<canvas id="pond-canvas" width="480" height="300">
    A woodland pond. The original photo is shown above.
</canvas>

<script>
    const photo = document.querySelector("#pond-photo");
    const pondCanvas = document.querySelector("#pond-canvas");
    const pondContext = pondCanvas.getContext("2d");

    function drawPondPhoto() {
        if (pondContext) {
            pondContext.drawImage(photo, 0, 0, pondCanvas.width, pondCanvas.height);
        }
    }

    if (photo.complete && photo.naturalWidth > 0) {
        drawPondPhoto();
    } else {
        photo.addEventListener("load", drawPondPhoto, { once: true });
    }
</script>
```

Replace `images/pond.jpg` with the path to an image in your project. `drawImage` can accept an image element and a destination position and size. The HTML image remains available if the drawing cannot be displayed.

## Create a small scene

This example combines a gradient, rectangles, a path, circles, and text to make an original dawn landscape for a field guide:

```html
<canvas id="dawn-scene" width="480" height="280">
    An illustration of a yellow sun rising above layered green hills.
</canvas>
<p>The scene shows sunrise over two hills, with a small bird in the sky.</p>

<script>
    const scene = document.querySelector("#dawn-scene");
    const drawing = scene.getContext("2d");

    if (drawing) {
        const morningSky = drawing.createLinearGradient(0, 0, 0, 280);
        morningSky.addColorStop(0, "#b7dce5");
        morningSky.addColorStop(1, "#fff1c1");
        drawing.fillStyle = morningSky;
        drawing.fillRect(0, 0, 480, 280);

        drawing.beginPath();
        drawing.arc(365, 75, 34, 0, 2 * Math.PI);
        drawing.fillStyle = "#e7a84b";
        drawing.fill();

        drawing.beginPath();
        drawing.moveTo(0, 210);
        drawing.lineTo(110, 125);
        drawing.lineTo(205, 210);
        drawing.closePath();
        drawing.fillStyle = "#5b8064";
        drawing.fill();

        drawing.beginPath();
        drawing.moveTo(95, 235);
        drawing.lineTo(265, 145);
        drawing.lineTo(430, 235);
        drawing.closePath();
        drawing.fillStyle = "#355e50";
        drawing.fill();

        drawing.beginPath();
        drawing.moveTo(300, 112);
        drawing.quadraticCurveTo(311, 100, 322, 112);
        drawing.quadraticCurveTo(333, 100, 344, 112);
        drawing.strokeStyle = "#293241";
        drawing.lineWidth = 3;
        drawing.stroke();

        drawing.font = "16px sans-serif";
        drawing.fillStyle = "#183a37";
        drawing.fillText("Dawn at Reedbank", 18, 28);
    }
</script>
```

The `quadraticCurveTo` calls add two curved sections to the bird's simple outline. The example draws from back to front: sky first, then the sun, hills, bird, and label.

## Redraw after an interaction

Canvas does not remember a collection of HTML shapes. It stores painted pixels. When a drawing changes, clear the bitmap and draw the new scene again:

```html
<button id="clear-sketch" type="button">Clear the sketch</button>
<canvas id="simple-sketch" width="320" height="180">
    A sketch area that can be cleared with the button.
</canvas>

<script>
    const sketch = document.querySelector("#simple-sketch");
    const sketchContext = sketch.getContext("2d");

    document.querySelector("#clear-sketch").addEventListener("click", () => {
        if (sketchContext) {
            sketchContext.clearRect(0, 0, sketch.width, sketch.height);
        }
    });
</script>
```

The button is a real HTML control, so it can be reached and activated with a keyboard. For interactive drawings, provide HTML controls or another keyboard-accessible way to perform the same actions.

## Make canvas content understandable

Canvas pixels do not automatically expose the objects or words drawn inside them as HTML content. Add fallback content inside `<canvas>` and provide a nearby description or data table when the drawing contains information people need:

```html
<canvas id="weekly-counts" width="400" height="220">
    A bar chart of bird sightings. Monday: 4, Tuesday: 7, Wednesday: 3.
</canvas>
<p>Three-day total: 14 bird sightings.</p>
```

For a chart, provide its values in text or a table as well. Do not make the only copy of important instructions, labels, or data part of a canvas bitmap. For interactive canvas content, make the same actions available through keyboard-operable HTML controls.

## Common mistakes

- Expecting `<canvas>` to draw without JavaScript.
- Forgetting to set its `width` and `height` attributes.
- Mixing up the horizontal `x` coordinate and vertical `y` coordinate.
- Styling the canvas to a very different aspect ratio and stretching the bitmap.
- Forgetting `beginPath` before drawing a separate path.
- Drawing an image before it has loaded.
- Assuming text or chart values painted into canvas behave like HTML text.
- Using only a visual drawing to communicate information that needs a text equivalent.
- Using canvas for content that ordinary HTML can represent more clearly.

## Exercises

1. Explain what the `<canvas>` element provides and what JavaScript provides.
2. Write a canvas with an ID of `map`, a width of 500, and a height of 300.
3. What are the default canvas bitmap dimensions when width and height are not set?
4. If a point is at `(0, 0)`, where is it located on the canvas? Which way does `y` increase?
5. Write JavaScript that gets the 2D context from a canvas with the ID `poster`.
6. Draw a filled rectangle at `(20, 30)` that is 100 units wide and 60 units tall.
7. Draw an outlined rectangle with a 3-unit line width.
8. Explain the difference between `fillRect`, `strokeRect`, and `clearRect`.
9. Use `moveTo` and `lineTo` to draw a triangle outline.
10. What does `closePath` do before a path is filled?
11. Draw a full circle centered at `(80, 80)` with a radius of 30.
12. Set a font and draw a short caption with `fillText`.
13. Create a vertical gradient with three color stops.
14. Why should important text also exist outside the canvas bitmap?
15. Explain why an image should be drawn after it has loaded.
16. Describe one way to provide an equivalent text description for a canvas chart.
17. Add a button that clears an existing drawing using `clearRect`.
18. Explain why a canvas interaction should also have a keyboard-accessible control.

## Coding challenges

### Challenge 1 - Geometric garden

Create a canvas scene using at least three filled rectangles, one outlined shape, and two circles. Add a short HTML description of what the picture contains.

### Challenge 2 - Sunrise landscape

Draw a sky with a gradient, a sun, and two overlapping hills. Choose colors that make each layer easy to distinguish. Describe the drawing in fallback text.

### Challenge 3 - Field guide chart

Draw a simple bar chart of five bird counts. Put the category names and exact values in an HTML list or table next to the canvas so the data is available without interpreting pixels.

### Challenge 4 - Load and frame a photo

Use an image from your own project. Draw it inside a canvas only after it has loaded, then add a border or simple shape on top. Keep useful `alt` text on the HTML image.

### Challenge 5 - Clearable sketch board

Create a canvas and a keyboard-operable button that clears it. Add a second button that redraws a simple scene. Keep the drawing code in a function so both the initial page and the redraw button can use it.

## Quick review

- `<canvas>` creates a bitmap drawing area. JavaScript draws through a rendering context.
- Use `getContext("2d")` for the 2D drawing API.
- Set the bitmap `width` and `height` attributes and work within those coordinates.
- Use rectangles, paths, arcs, text, gradients, and loaded images to create drawings.
- Clear pixels with `clearRect` before drawing an updated frame.
- Keep headings, important text, and data in HTML, with fallback or equivalent text for visual content.
- Provide keyboard-operable HTML controls for interactive canvas features.

| [Previous: Reserve a Place on a Guided Bird Walk](081-reserve-a-place-on-a-guided-bird-walk.md) | [Next: Create Scalable Graphics with SVG](083-create-scalable-graphics-with-svg.md) |
| --- | ---: |

## References

- [Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
