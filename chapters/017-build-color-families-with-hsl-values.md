| [Previous: Read and Build Hexadecimal Colors](016-read-and-build-hexadecimal-colors.md) | [Next: Connect HTML Pages to CSS Stylesheets](018-connect-html-pages-to-css-stylesheets.md) |
| --- | ---: |

# 017 - Build Color Families with HSL Values

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 016

**Core idea:** HSL describes a color through its hue, saturation, and lightness. Keeping some values fixed while changing another makes it easier to create related colors.

## What you will learn

- Read the hue, saturation, and lightness parts of an `hsl()` value.
- Find common colors around the hue circle.
- Create vivid and muted colors by changing saturation.
- Create darker and lighter colors by changing lightness.
- Build neutral gray values with zero saturation.
- Add transparency with an `hsla()` alpha value.
- Practice with exercises and a coding challenge.

## Use HSL to describe a color

HSL stands for hue, saturation, and lightness. In a CSS `hsl()` value, these three parts appear in that order:

~~~css
hsl(hue, saturation, lightness)
~~~

For example:

~~~html
<p style="color: hsl(145, 45%, 32%);">
    A dark leafy-green sentence.
</p>
~~~

The first value is the hue. The second and third values are percentages. HSL is a CSS color format, and these examples use it inside an HTML `style` attribute.

## Find colors on the hue circle

Hue is an angle around a color wheel, usually written as a number from `0` to `360`. You do not add a percent sign to the hue value.

| Hue | Approximate color |
| ---: | --- |
| `0` or `360` | Red |
| `60` | Yellow |
| `120` | Green |
| `180` | Cyan |
| `240` | Blue |
| `300` | Magenta |

Here are the values in a page:

~~~html
<p style="background-color: hsl(0, 100%, 50%);">Red</p>
<p style="background-color: hsl(60, 100%, 50%);">Yellow</p>
<p style="background-color: hsl(120, 100%, 35%);">Green</p>
<p style="background-color: hsl(180, 100%, 40%);">Cyan</p>
<p style="background-color: hsl(240, 100%, 50%); color: white;">Blue</p>
<p style="background-color: hsl(300, 100%, 45%);">Magenta</p>
~~~

The color wheel loops back to red at `360` degrees:

~~~css
hsl(0, 100%, 50%)
hsl(360, 100%, 50%)
~~~

Those two values identify the same point on the hue circle.

## Control vividness with saturation

Saturation describes how vivid or muted a color is. At `100%`, the color is fully saturated. At `0%`, no hue remains visible and the result is a gray with the chosen lightness.

These samples keep hue and lightness fixed while reducing saturation:

~~~html
<p style="background-color: hsl(12, 100%, 50%);">100% saturation</p>
<p style="background-color: hsl(12, 80%, 50%);">80% saturation</p>
<p style="background-color: hsl(12, 60%, 50%);">60% saturation</p>
<p style="background-color: hsl(12, 40%, 50%);">40% saturation</p>
<p style="background-color: hsl(12, 20%, 50%);">20% saturation</p>
<p style="background-color: hsl(12, 0%, 50%);">0% saturation</p>
~~~

As saturation goes down, the red becomes less vivid and moves toward gray. Its lightness stays at `50%` in every sample.

Use saturation to create several related colors with different levels of intensity:

~~~html
<p style="background-color: hsl(145, 75%, 42%);">Vivid leaf</p>
<p style="background-color: hsl(145, 40%, 42%);">Muted leaf</p>
<p style="background-color: hsl(145, 15%, 42%);">Gray-green</p>
~~~

The hue and lightness remain the same. Only the saturation changes.

## Control darkness and lightness

Lightness sets how dark or light an HSL color is:

- `0%` is black.
- `50%` is the middle lightness for that hue and saturation.
- `100%` is white.

These values keep hue and saturation fixed while changing lightness:

~~~html
<p style="background-color: hsl(145, 65%, 0%); color: white;">0% lightness</p>
<p style="background-color: hsl(145, 65%, 20%); color: white;">20% lightness</p>
<p style="background-color: hsl(145, 65%, 40%);">40% lightness</p>
<p style="background-color: hsl(145, 65%, 50%);">50% lightness</p>
<p style="background-color: hsl(145, 65%, 70%);">70% lightness</p>
<p style="background-color: hsl(145, 65%, 100%);">100% lightness</p>
~~~

At `0%`, the color is black. At `100%`, it is white. Between them, the hue and saturation influence the color.

To make a set of tints and shades, keep the hue and saturation steady and adjust lightness:

~~~html
<p style="background-color: hsl(210, 55%, 25%); color: white;">Deep blue</p>
<p style="background-color: hsl(210, 55%, 42%); color: white;">Blue</p>
<p style="background-color: hsl(210, 55%, 62%);">Light blue</p>
<p style="background-color: hsl(210, 55%, 82%);">Pale blue</p>
~~~

HSL lightness is a color parameter, not a guarantee that text over the color will be readable. Always check the foreground and background together.

## Make a gray scale with HSL

Set saturation to `0%` to remove the hue. Change only lightness to make different grays:

~~~html
<p style="background-color: hsl(0, 0%, 15%); color: white;">Near black</p>
<p style="background-color: hsl(0, 0%, 30%); color: white;">Dark gray</p>
<p style="background-color: hsl(0, 0%, 50%);">Middle gray</p>
<p style="background-color: hsl(0, 0%, 70%);">Light gray</p>
<p style="background-color: hsl(0, 0%, 90%);">Near white</p>
~~~

When saturation is zero, the hue does not affect the visible color. These two samples are both the same gray:

~~~css
hsl(0, 0%, 50%)
hsl(245, 0%, 50%)
~~~

## Change one HSL part at a time

Begin with a muted green:

~~~css
hsl(145, 45%, 40%)
~~~

Change only hue to move around the wheel:

~~~html
<p style="background-color: hsl(105, 45%, 40%);">Hue 105</p>
<p style="background-color: hsl(145, 45%, 40%);">Hue 145</p>
<p style="background-color: hsl(185, 45%, 40%);">Hue 185</p>
~~~

Change only saturation to make the color more or less vivid:

~~~html
<p style="background-color: hsl(145, 20%, 40%);">Low saturation</p>
<p style="background-color: hsl(145, 45%, 40%);">Starting saturation</p>
<p style="background-color: hsl(145, 80%, 40%);">High saturation</p>
~~~

Change only lightness to create a darker or lighter version:

~~~html
<p style="background-color: hsl(145, 45%, 25%); color: white;">Dark</p>
<p style="background-color: hsl(145, 45%, 40%);">Starting lightness</p>
<p style="background-color: hsl(145, 45%, 65%);">Light</p>
~~~

Keeping two values fixed makes it easier to see what the third value changes.

## Add opacity with HSLA

HSLA adds an alpha value to hue, saturation, and lightness:

~~~css
hsla(hue, saturation, lightness, alpha)
~~~

The alpha value is a decimal from `0` to `1`:

- `0` is fully transparent.
- `0.5` is half opaque.
- `1` is fully opaque.

These examples keep the same HSL color and vary only alpha:

~~~html
<p style="background-color: hsla(18, 70%, 48%, 0);">Alpha 0</p>
<p style="background-color: hsla(18, 70%, 48%, 0.2);">Alpha 0.2</p>
<p style="background-color: hsla(18, 70%, 48%, 0.4);">Alpha 0.4</p>
<p style="background-color: hsla(18, 70%, 48%, 0.6);">Alpha 0.6</p>
<p style="background-color: hsla(18, 70%, 48%, 0.8);">Alpha 0.8</p>
<p style="background-color: hsla(18, 70%, 48%, 1);">Alpha 1</p>
~~~

The base color stays the same. Lower alpha lets more of the background behind the color show through. The appearance depends on the background it overlaps.

When alpha is `0` on a `background-color`, the background paint is transparent, but the element remains in the page and keeps its normal layout space.

## Use HSL colors in a page

HSL values work wherever CSS accepts a color, including text, backgrounds, and borders:

~~~html
<h1 style="color: hsl(150, 45%, 28%);">Moss and Morning</h1>
<p style="background-color: hsl(45, 55%, 90%);">A pale warm surface.</p>
<p style="border: 2px solid hsl(18, 55%, 42%);">A terracotta outline.</p>
~~~

A border needs a width and a style as well as a color. The examples keep the CSS directly in `style` attributes so each value is easy to spot.

## A small HSL palette

This page makes a green color family by changing lightness while keeping hue and saturation consistent.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Moss and Morning Color Notes</title>
    </head>
    <body style="background-color: hsl(45, 35%, 94%); color: hsl(150, 20%, 16%);">
        <main>
            <h1 style="color: hsl(150, 45%, 28%);">Moss and Morning</h1>
            <p>A fictional palette for a quiet garden journal.</p>

            <section>
                <h2>One hue, four lightness values</h2>
                <p style="background-color: hsl(150, 45%, 22%); color: white;">
                    Deep moss: hsl(150, 45%, 22%)
                </p>
                <p style="background-color: hsl(150, 45%, 34%); color: white;">
                    Garden leaf: hsl(150, 45%, 34%)
                </p>
                <p style="background-color: hsl(150, 45%, 60%);">
                    New growth: hsl(150, 45%, 60%)
                </p>
                <p style="background-color: hsl(150, 45%, 82%);">
                    Pale sage: hsl(150, 45%, 82%)
                </p>
            </section>

            <section>
                <h2>A softer accent</h2>
                <p style="background-color: hsl(18, 55%, 48%); color: #26322a;">
                    Clay: hsl(18, 55%, 48%)
                </p>
                <p style="border: 2px solid hsl(18, 55%, 48%);">
                    A matching outline.
                </p>
            </section>
        </main>
    </body>
</html>
~~~

The green samples share the same hue and saturation, so only their lightness differs. The clay accent uses a different hue.

## Practice exercises

Try each task in a small HTML page.

### Exercise 1 - Label the HSL parts

For `hsl(210, 65%, 42%)`, identify the hue, saturation, and lightness values.

### Exercise 2 - Find the hue

Write the approximate hue angle for each color:

1. Red
2. Yellow
3. Green
4. Cyan
5. Blue
6. Magenta

### Exercise 3 - Change the hue only

Start with `hsl(145, 45%, 40%)`. Write two variations that move the hue toward yellow and cyan. Keep saturation and lightness unchanged.

### Exercise 4 - Reduce saturation

Create a row of five red swatches with saturation values of `100%`, `75%`, `50%`, `25%`, and `0%`. Keep hue at `0` and lightness at `50%`.

### Exercise 5 - Change lightness

Create five blue swatches using hue `240` and saturation `60%`. Use lightness values from dark to light, including `0%`, `25%`, `50%`, `75%`, and `100%`.

### Exercise 6 - Create gray values

Write four HSL colors for dark, medium, light, and very light gray. Set saturation to `0%` and adjust lightness.

### Exercise 7 - Tune alpha

Write the same HSL color with alpha values `0`, `0.25`, `0.5`, `0.75`, and `1`. Place the samples over a colored parent background.

### Exercise 8 - Explain what changed

For each pair, name the HSL part that changed and describe the likely result:

1. `hsl(25, 70%, 45%)` and `hsl(55, 70%, 45%)`
2. `hsl(25, 70%, 45%)` and `hsl(25, 30%, 45%)`
3. `hsl(25, 70%, 25%)` and `hsl(25, 70%, 65%)`

### Exercise 9 - Check contrast

Choose a text color for a swatch with `hsl(215, 70%, 30%)`, then choose a text color for a swatch with `hsl(45, 70%, 85%)`. Explain why the choices differ.

### Exercise 10 - Label every color

Create three HSL swatches and put their HSL values in visible text. Make sure the labels remain clear even if someone cannot distinguish the swatch colors.

## Coding challenge - Build an HSL color family card

Create a static HTML page for a fictional place, club, cafe, garden, or reading room. Include:

- A page title, one `h1`, and at least three `h2` sections.
- A palette with at least five labeled HSL color swatches.
- Three related colors that keep hue and saturation fixed while lightness changes.
- One vivid color and one muted color that keep hue and lightness fixed while saturation changes.
- A gray scale made with `0%` saturation.
- One HSLA swatch with partial transparency shown over two different backgrounds.
- A readable text color for every dark swatch.
- A short explanation of what each color group is for.

Use original labels and wording. Compare the paired examples and explain which HSL value you changed. Check that the page stays readable and that its labels communicate the colors without relying on color alone.

## Quick self-check

1. What do the letters HSL stand for?
2. What values describe the hue of red, green, and blue?
3. What does `0%` saturation do?
4. What does `0%` lightness create?
5. What does `100%` lightness create?
6. Which HSL value can you change to make a color more muted?
7. What does the alpha value in `hsla()` control?
8. Why can two colors with the same HSL lightness still need different text colors?

## Summary

- HSL means hue, saturation, and lightness, in that order.
- Hue is an angle from `0` to `360` around the color wheel.
- Saturation controls how vivid or muted a color is. Zero saturation creates gray.
- Lightness ranges from `0%` for black to `100%` for white.
- Keep two values fixed while changing the third to make controlled color variations.
- A saturation of zero makes the hue value irrelevant to the resulting gray.
- HSLA adds an alpha value from `0` for transparent to `1` for opaque.
- A transparent color blends with what is behind it.
- Check text and background contrast rather than assuming HSL lightness guarantees readability.

| [Previous: Read and Build Hexadecimal Colors](016-read-and-build-hexadecimal-colors.md) | [Next: Connect HTML Pages to CSS](018-connect-html-pages-to-css-stylesheets.md) |
| --- | ---: |

## References

- [HSL color values](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/hsl)
