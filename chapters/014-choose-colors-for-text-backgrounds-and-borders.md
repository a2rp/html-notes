| [Previous: Leave Clear Notes in HTML with Comments](013-leave-clear-notes-in-html-with-comments.md) | [Next: Mix Red, Green, and Blue into CSS Colors](015-mix-red-green-and-blue-into-css-colors.md) |
| --- | ---: |

# 014 - Choose Colors for Text, Backgrounds, and Borders

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 013

**Core idea:** An HTML page can use CSS color values to set text, backgrounds, and borders. Named colors, RGB, hexadecimal, and HSL describe colors in different ways, and alpha values add transparency.

## What you will learn

- Apply a CSS color value to text, a background, or a border.
- Use named colors for quick examples.
- Read and write RGB and hexadecimal color values.
- Understand hue, saturation, and lightness in HSL.
- Add transparency with RGBA or HSLA values.
- Choose readable color combinations and avoid using color as the only signal.
- Practice with exercises and a coding challenge.

## Colors on an HTML page

Color values are part of CSS. In the examples in this chapter, CSS declarations go inside an HTML element's `style` attribute so you can see them in a small page.

~~~html
<p style="color: darkgreen;">The text is dark green.</p>
~~~

The `color` property changes the text color. HTML provides the page structure, and the CSS declaration provides the color.

The same color can be used for a background or a border:

~~~html
<p style="background-color: lightyellow;">This paragraph has a pale background.</p>
<p style="border: 2px solid slateblue;">This paragraph has a blue border.</p>
~~~

The border example uses the `border` shorthand. It gives the border a width, line style, and color. A border color by itself may not be visible if the border has no style or width.

## Use a named color

CSS includes named colors such as `tomato`, `royalblue`, `seagreen`, `gold`, and `slategray`. A name can make a short example easy to read.

~~~html
<h1 style="color: seagreen;">Neighborhood Seed Exchange</h1>
<p style="background-color: lemonchiffon;">Bring a small packet to share.</p>
<p style="border: 2px solid tomato;">Registration closes on Friday.</p>
~~~

Named colors are convenient, but the name alone may not tell you exactly how the final page will look beside other colors. Use consistent values when creating a palette.

## Set text, background, and border colors

The `color` property changes text. The `background-color` property fills an element's background. A border declaration can also include a color.

~~~html
<section style="background-color: #eef4e9; color: #223326;">
    <h2>Seed Library</h2>
    <p>Borrow seeds, grow a plant, and share what you learn.</p>
</section>

<p style="border: 3px solid #426b52;">
    The return box is beside the greenhouse.
</p>
~~~

The text and background are separate choices. A light background usually needs a dark text color. A dark background usually needs a light text color.

## Understand RGB values

RGB stands for red, green, and blue. An `rgb()` value gives the amount of each color channel, usually with a number from `0` to `255`.

~~~css
rgb(red, green, blue)
~~~

For example:

~~~html
<p style="color: rgb(255, 0, 0);">This text is bright red.</p>
<p style="color: rgb(0, 128, 0);">This text is green.</p>
<p style="color: rgb(0, 0, 255);">This text is blue.</p>
~~~

Each number controls one channel:

- `rgb(255, 0, 0)` uses full red with no green or blue.
- `rgb(0, 255, 0)` uses full green with no red or blue.
- `rgb(0, 0, 255)` uses full blue with no red or green.
- `rgb(0, 0, 0)` is black because all channels are off.
- `rgb(255, 255, 255)` is white because all channels are at their maximum.

Mixing the channels creates many other colors:

~~~html
<p style="background-color: rgb(255, 165, 0);">Orange</p>
<p style="background-color: rgb(128, 0, 128);">Purple</p>
<p style="background-color: rgb(40, 110, 80);">Deep garden green</p>
~~~

The order matters. `rgb(40, 110, 80)` means 40 red, 110 green, and 80 blue.

## Read hexadecimal colors

Hexadecimal color values begin with `#` and commonly use six hexadecimal digits. The first pair represents red, the second pair green, and the third pair blue.

~~~css
#RRGGBB
~~~

Each pair ranges from `00` to `FF`. Hexadecimal uses the digits `0` to `9` and the letters `A` to `F`.

~~~html
<p style="color: #ff0000;">Red</p>
<p style="color: #008000;">Green</p>
<p style="color: #0000ff;">Blue</p>
<p style="color: #000000;">Black</p>
<p style="color: #ffffff;">White</p>
~~~

Hex letters can be uppercase or lowercase. These values represent the same color:

~~~css
#2f6b52
#2F6B52
~~~

Here is one color written as RGB and hexadecimal:

~~~html
<p style="color: rgb(47, 107, 82);">RGB version</p>
<p style="color: #2f6b52;">Hexadecimal version</p>
~~~

The two values describe the same red, green, and blue channel amounts.

## Describe colors with HSL

HSL stands for hue, saturation, and lightness. An `hsl()` value gives these three parts:

~~~css
hsl(hue, saturation, lightness)
~~~

- **Hue** chooses a position on a color wheel, usually from `0` to `360` degrees.
- **Saturation** describes how vivid or gray a color is, from `0%` to `100%`.
- **Lightness** describes how dark or light it is, from `0%` to `100%`.

Common hue positions include red near `0`, yellow near `60`, green near `120`, cyan near `180`, blue near `240`, and magenta near `300`.

~~~html
<p style="background-color: hsl(0, 100%, 50%);">Red</p>
<p style="background-color: hsl(120, 100%, 35%);">Dark green</p>
<p style="background-color: hsl(210, 70%, 55%);">Blue</p>
~~~

Changing saturation or lightness while keeping the hue creates related shades:

~~~html
<p style="background-color: hsl(145, 55%, 25%);">Deep green</p>
<p style="background-color: hsl(145, 55%, 45%);">Medium green</p>
<p style="background-color: hsl(145, 55%, 75%);">Pale green</p>
~~~

In these examples the hue and saturation stay the same. The lightness changes from darker to lighter.

## Add transparency with alpha

An alpha value controls how opaque or transparent a color is. An alpha of `1` is fully opaque. An alpha of `0` is fully transparent. Values between them are partly transparent.

`rgba()` adds alpha to the red, green, and blue channels:

~~~css
rgba(red, green, blue, alpha)
~~~

~~~html
<p style="background-color: rgba(30, 80, 60, 1);">Fully opaque</p>
<p style="background-color: rgba(30, 80, 60, 0.5);">Partly transparent</p>
<p style="background-color: rgba(30, 80, 60, 0);">Fully transparent</p>
~~~

`hsla()` adds alpha to hue, saturation, and lightness:

~~~html
<p style="background-color: hsla(145, 40%, 35%, 0.75);">
    Green with 75 percent opacity
</p>
~~~

Transparency lets the background behind an element show through. The visible result depends on what is behind it, so check the color in its actual context.

## Compare different color formats

These values describe a similar orange color in different formats:

~~~html
<p style="background-color: tomato;">Named color</p>
<p style="background-color: rgb(255, 99, 71);">RGB color</p>
<p style="background-color: #ff6347;">Hexadecimal color</p>
<p style="background-color: hsl(9, 100%, 64%);">HSL color</p>
~~~

You can choose whichever format is easiest to understand and maintain. A project can use several formats, but a small palette is easier to manage when its values follow a consistent style.

| Format | Example | What it describes |
| --- | --- | --- |
| Named color | `tomato` | A built-in CSS color name |
| RGB | `rgb(255, 99, 71)` | Red, green, and blue channel amounts |
| Hexadecimal | `#ff6347` | Red, green, and blue channel pairs |
| HSL | `hsl(9, 100%, 64%)` | Hue, saturation, and lightness |
| RGBA | `rgba(255, 99, 71, 0.5)` | RGB channels and alpha opacity |
| HSLA | `hsla(9, 100%, 64%, 0.5)` | HSL values and alpha opacity |

## Make a small palette

A palette is a set of colors chosen to work together. Start with a background, a text color, and one accent color. Add more only when they help distinguish parts of the page.

~~~html
<main style="background-color: #f4f0e6; color: #202b26;">
    <h1 style="color: #245b45;">The Garden Journal</h1>
    <p>Notes from a small community growing space.</p>
    <p style="border: 2px solid #b65a3c;">
        Next gathering: Saturday at 10:00 AM.
    </p>
</main>
~~~

This palette uses a pale background, dark text, green for the main heading, and a warm border for the event detail.

## Keep color combinations readable

Color should support the message rather than make the page harder to read.

- Check that text stands out clearly from its background.
- Avoid pale text on a pale background and dark text on a dark background.
- Do not communicate meaning through color alone. Add a word, symbol, or other clear cue too.
- Check transparent colors on the background where they will actually appear.
- Use a small number of repeated colors so the page feels consistent.

For example, a schedule should not mark a canceled event only with a red background. Add a clear word as well:

~~~html
<p style="background-color: mistyrose; color: #641b1b;">
    Canceled: Garden tour, Saturday at 10:00 AM.
</p>
~~~

The word `Canceled` communicates the status even when someone cannot distinguish the colors.

## A color sample page

This page uses named, RGB, hexadecimal, and HSL values in a simple color guide.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Color Notes from the Garden</title>
    </head>
    <body style="background-color: #f5f2e8; color: #26312a;">
        <main>
            <h1 style="color: seagreen;">Color Notes from the Garden</h1>
            <p>Compare four ways to describe colors in CSS.</p>

            <section>
                <h2>Named color</h2>
                <p style="background-color: darkseagreen;">A soft green swatch</p>
            </section>

            <section>
                <h2>RGB color</h2>
                <p style="background-color: rgb(67, 118, 82);">
                    A leafy green swatch
                </p>
            </section>

            <section>
                <h2>Hexadecimal color</h2>
                <p style="background-color: #d49a42;">A warm yellow swatch</p>
            </section>

            <section>
                <h2>HSL color</h2>
                <p style="background-color: hsl(18, 55%, 48%);">
                    A terracotta swatch
                </p>
            </section>

            <p style="border: 2px solid #26312a;">
                The same dark color outlines this note.
            </p>
        </main>
    </body>
</html>
~~~

The page uses color values in the `style` attribute. The text in each sample still names the color format, so the page does not rely on color alone to explain the examples.

## Practice exercises

Try these tasks in a small HTML file.

### Exercise 1 - Match the property to its job

Match each CSS property to what it changes:

1. `color`
2. `background-color`
3. `border`

Jobs:

- Sets the element's text color.
- Sets the fill behind the element's content.
- Sets a line around the element, including its width, style, and color.

### Exercise 2 - Use named colors

Write three paragraphs:

1. One with tomato text.
2. One with a lightyellow background.
3. One with a 2 pixel solid slateblue border.

### Exercise 3 - Read RGB channels

For each value, name which channel is strongest and identify the basic color:

1. `rgb(255, 0, 0)`
2. `rgb(0, 255, 0)`
3. `rgb(0, 0, 255)`
4. `rgb(255, 255, 0)`

### Exercise 4 - Write hexadecimal values

Write the full six-digit hexadecimal values for:

1. Red: `255` red, `0` green, `0` blue.
2. Black: all three channels are `0`.
3. White: all three channels are `255`.

### Exercise 5 - Adjust an HSL shade

Start with `hsl(145, 55%, 45%)`.

1. Make a darker shade by lowering lightness.
2. Make a paler shade by raising lightness.
3. Make the color less vivid by lowering saturation.

Keep the other values unchanged each time.

### Exercise 6 - Add transparency

Write two backgrounds using the same RGB color:

1. One fully opaque with an alpha of `1`.
2. One half opaque with an alpha of `0.5`.

Describe what happens to the background behind the second one.

### Exercise 7 - Improve readability

This page uses pale text on a pale background. Change the colors so that the words are easier to read:

~~~html
<p style="color: #eeeeee; background-color: #ffffff;">
    The workshop starts at 9:00 AM.
</p>
~~~

### Exercise 8 - Do not rely on color alone

Rewrite this event status so it communicates the meaning without requiring the reader to identify the color:

~~~html
<p style="color: red;">Garden tour</p>
~~~

### Exercise 9 - Compare color formats

Create four swatches that look like the same orange. Use a named color, RGB, hexadecimal, and HSL. Add a visible label beside each one that names the format.

## Coding challenge - Design a garden color guide

Create a single HTML page that introduces an original four-color palette for a fictional community space. Include:

- A page title, one `h1`, and at least three `h2` headings.
- A background color and a readable text color.
- One named color, one RGB color, one six-digit hexadecimal color, and one HSL color.
- At least one border that uses a color value.
- One RGBA or HSLA color with partial transparency.
- A visible label for every color swatch.
- A canceled or changed event that uses both color and text to communicate its status.
- A short explanation of why the palette fits your community space.

Use your own color choices and wording. Check the page on both light and dark parts of its design. Make sure the foreground text remains easy to read and that the meaning still makes sense without color.

## Quick self-check

1. Which CSS property changes text color?
2. How many channels does an RGB color have, and what do they represent?
3. What do the three pairs in a six-digit hexadecimal color represent?
4. What does hue describe in an HSL value?
5. What does an alpha value of `0` mean?
6. What does an alpha value of `1` mean?
7. Why should a status not be shown only through color?
8. Why should text and background colors be checked together?

## Summary

- CSS color values can be used in HTML through the `style` attribute.
- `color` changes text, `background-color` changes a background, and `border` can include a border color.
- Named colors are readable for quick examples.
- RGB uses red, green, and blue channel values from `0` to `255`.
- Six-digit hexadecimal values use one pair for each RGB channel.
- HSL describes hue, saturation, and lightness.
- RGBA and HSLA add an alpha value for opacity.
- Transparent colors blend with whatever is behind them.
- Choose readable foreground and background colors, and never use color as the only way to communicate meaning.

| [Previous: Leave Clear Notes in HTML with Comments](013-leave-clear-notes-in-html-with-comments.md) | [Next: Mix Red, Green, and Blue into CSS Colors](015-mix-red-green-and-blue-into-css-colors.md) |
| --- | ---: |

## References

- [CSS colors](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value)
