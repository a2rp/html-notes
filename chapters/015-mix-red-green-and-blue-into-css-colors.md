| [Previous: Choose Colors for Text, Backgrounds, and Borders](014-choose-colors-for-text-backgrounds-and-borders.md) | [Next: Read and Build Hexadecimal Colors](016-read-and-build-hexadecimal-colors.md) |
| --- | ---: |

# 015 - Mix Red, Green, and Blue into CSS Colors

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 014

**Core idea:** RGB colors mix red, green, and blue light using three channel values. RGBA adds a fourth value that controls the color's opacity.

## What you will learn

- Read the red, green, and blue channels in an `rgb()` value.
- Build primary, secondary, black, white, and gray colors from channel values.
- Understand how changing a channel changes the result.
- Use `rgba()` to set the opacity of a color.
- Check how transparent colors blend with the background behind them.
- Practice with exercises and a coding challenge.

## RGB is a color made from three channels

RGB stands for red, green, and blue. Each channel controls how much of that colored light contributes to the final color.

~~~css
rgb(red, green, blue)
~~~

In the common numeric form, each channel is a whole number from `0` to `255`:

- `0` means none of that channel.
- `255` means the channel is at its highest value.
- Values in between add some of that channel.

Use the value in a CSS declaration, such as the `color` or `background-color` property:

~~~html
<p style="color: rgb(40, 90, 65);">A forest green sentence.</p>
~~~

The first number is red, the second is green, and the third is blue. The order is always red, green, then blue.

## Begin with the three pure channels

Set one channel to `255` and the other two to `0` to see each channel on its own:

~~~html
<p style="background-color: rgb(255, 0, 0);">Red channel only</p>
<p style="background-color: rgb(0, 255, 0);">Green channel only</p>
<p style="background-color: rgb(0, 0, 255);">Blue channel only</p>
~~~

The channel with the nonzero value supplies the visible color. These are the primary light colors used by RGB displays.

## Mix two channels

When two channels are high and the third is off, they combine into a secondary color:

~~~html
<p style="background-color: rgb(255, 255, 0);">Red plus green makes yellow.</p>
<p style="background-color: rgb(0, 255, 255);">Green plus blue makes cyan.</p>
<p style="background-color: rgb(255, 0, 255);">Red plus blue makes magenta.</p>
~~~

All three channels can be mixed in different amounts too:

~~~html
<p style="background-color: rgb(245, 125, 70);">Warm orange</p>
<p style="background-color: rgb(70, 145, 190);">Ocean blue</p>
<p style="background-color: rgb(112, 82, 145);">Muted violet</p>
~~~

For `rgb(245, 125, 70)`, there is a lot of red, some green, and less blue. Changing any one number changes the resulting color.

## Read a color value one channel at a time

Take this value:

~~~css
rgb(32, 118, 84)
~~~

Read the channels from left to right:

1. Red is `32`, so there is a little red.
2. Green is `118`, so there is more green than red.
3. Blue is `84`, so there is some blue, but less than green.

The combined color looks green because green is its strongest channel. RGB numbers describe light amounts, but our eyes perceive the mix as one color.

## See the channel range

These examples keep two channels at zero and increase the red channel:

~~~html
<p style="background-color: rgb(0, 0, 0);">Red 0</p>
<p style="background-color: rgb(64, 0, 0);">Red 64</p>
<p style="background-color: rgb(128, 0, 0);">Red 128</p>
<p style="background-color: rgb(192, 0, 0);">Red 192</p>
<p style="background-color: rgb(255, 0, 0);">Red 255</p>
~~~

As the red channel increases, the red light becomes stronger. The same range applies independently to green and blue.

Each channel has `256` possible whole-number settings, counting both `0` and `255`. The three channels can describe `256 × 256 × 256`, or `16,777,216`, RGB combinations.

## Make black, white, and gray

Black has no red, green, or blue light. White uses the maximum value for all three channels:

~~~html
<p style="background-color: rgb(0, 0, 0); color: white;">Black</p>
<p style="background-color: rgb(255, 255, 255); color: black;">White</p>
~~~

When all three channel values are equal, the result is a shade of gray:

~~~html
<p style="background-color: rgb(48, 48, 48); color: white;">Dark gray</p>
<p style="background-color: rgb(128, 128, 128); color: white;">Middle gray</p>
<p style="background-color: rgb(208, 208, 208); color: black;">Light gray</p>
~~~

Keeping the channels equal removes a color bias. Raising all three equally makes the gray lighter. Lowering all three equally makes it darker.

## Change one channel to tune a color

Start with a green that uses all three channels:

~~~css
rgb(45, 120, 80)
~~~

Change only the red channel to compare the results:

~~~html
<p style="background-color: rgb(20, 120, 80);">Less red</p>
<p style="background-color: rgb(45, 120, 80);">Starting color</p>
<p style="background-color: rgb(90, 120, 80);">More red</p>
~~~

Now keep red and green fixed while changing blue:

~~~html
<p style="background-color: rgb(45, 120, 30);">Less blue</p>
<p style="background-color: rgb(45, 120, 80);">Starting color</p>
<p style="background-color: rgb(45, 120, 150);">More blue</p>
~~~

Comparing variations side by side is a useful way to learn what each channel does. Remember that changing one channel also changes the full mixed color.

## Add opacity with RGBA

RGBA adds an alpha channel to the red, green, and blue channels:

~~~css
rgba(red, green, blue, alpha)
~~~

Alpha is a decimal number from `0` to `1`:

- `0` means fully transparent.
- `0.5` means half opaque.
- `1` means fully opaque.

Here are several versions of the same orange with different alpha values:

~~~html
<p style="background-color: rgba(230, 100, 45, 0);">Alpha 0</p>
<p style="background-color: rgba(230, 100, 45, 0.2);">Alpha 0.2</p>
<p style="background-color: rgba(230, 100, 45, 0.4);">Alpha 0.4</p>
<p style="background-color: rgba(230, 100, 45, 0.6);">Alpha 0.6</p>
<p style="background-color: rgba(230, 100, 45, 0.8);">Alpha 0.8</p>
<p style="background-color: rgba(230, 100, 45, 1);">Alpha 1</p>
~~~

All six colors have the same RGB channels. Only the opacity changes. A lower alpha lets more of the background behind the color show through.

## Check what is behind a transparent color

Transparency is easiest to understand when a color is placed over different backgrounds:

~~~html
<div style="background-color: #f4eee0; padding: 1rem;">
    <p style="background-color: rgba(28, 105, 75, 0.5);">
        Half-opaque green over a light background.
    </p>
</div>

<div style="background-color: #30343b; color: white; padding: 1rem;">
    <p style="background-color: rgba(28, 105, 75, 0.5);">
        The same green over a dark background.
    </p>
</div>
~~~

The two green backgrounds look different because they blend with different colors underneath. Do not judge a transparent color by looking at it alone.

When alpha is `0` on a `background-color`, the background paint is fully transparent, but the element is still part of the page and still takes up its normal space.

## Apply RGBA to text and borders

RGBA can be used for text as well as backgrounds:

~~~html
<p style="color: rgba(30, 45, 60, 0.65);">
    This text uses a partly transparent text color.
</p>
~~~

It can also set the color portion of a border declaration:

~~~html
<p style="border: 3px solid rgba(45, 110, 80, 0.7);">
    This border is partly transparent.
</p>
~~~

Alpha applies to the particular color value where it is used. An alpha background does not make the text inside its element transparent.

## A small RGB palette

This example creates a group of labeled swatches. Each background uses a different RGB combination, and each visible label names the color.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>RGB Color Field Guide</title>
    </head>
    <body style="background-color: #f4f1e8; color: #222a25;">
        <main>
            <h1>RGB Color Field Guide</h1>
            <p>Each swatch is built by mixing red, green, and blue.</p>

            <section>
                <h2>Garden greens</h2>
                <p style="background-color: rgb(32, 86, 58); color: white;">
                    Pine: rgb(32, 86, 58)
                </p>
                <p style="background-color: rgb(74, 132, 92); color: white;">
                    Leaf: rgb(74, 132, 92)
                </p>
                <p style="background-color: rgb(156, 190, 125);">
                    Sage: rgb(156, 190, 125)
                </p>
            </section>

            <section>
                <h2>Gray steps</h2>
                <p style="background-color: rgb(72, 72, 72); color: white;">
                    Dark: rgb(72, 72, 72)
                </p>
                <p style="background-color: rgb(144, 144, 144);">
                    Medium: rgb(144, 144, 144)
                </p>
                <p style="background-color: rgb(216, 216, 216);">
                    Light: rgb(216, 216, 216)
                </p>
            </section>
        </main>
    </body>
</html>
~~~

The labels make the examples understandable even if a person cannot distinguish the colors. The text color is adjusted where a dark swatch needs light text.

## Practice exercises

Try these in your own HTML file.

### Exercise 1 - Label the channels

For `rgb(84, 142, 203)`, write down the red, green, and blue values in order. Which channel is strongest?

### Exercise 2 - Build primary colors

Write one paragraph for each pure RGB channel:

1. Red only.
2. Green only.
3. Blue only.

Use `255` for the active channel and `0` for the other two.

### Exercise 3 - Mix secondary colors

Write RGB values for yellow, cyan, and magenta by setting two channels to `255` and one channel to `0`.

### Exercise 4 - Make grayscale swatches

Create four gray backgrounds with equal values for red, green, and blue. Make each next swatch lighter than the one before it.

### Exercise 5 - Estimate the color

Describe how each color might look before viewing it in a browser:

1. `rgb(210, 80, 40)`
2. `rgb(35, 105, 190)`
3. `rgb(120, 120, 120)`

Then write one sentence about which channel affected your prediction most.

### Exercise 6 - Change one channel

Start with `rgb(50, 100, 150)`. Write two variations that change only the red channel, one lower and one higher. Keep green and blue the same.

### Exercise 7 - Tune alpha

Create the same blue background three times using alpha values `0.25`, `0.5`, and `0.9`. Place them over a pale parent background and compare them.

### Exercise 8 - Explain the transparent result

What changes between these declarations, and what stays the same?

~~~css
rgba(180, 70, 30, 0.25)
rgba(180, 70, 30, 0.75)
~~~

### Exercise 9 - Fix the channel order

The desired color is mostly blue, with a little red and almost no green. Rewrite this value with the correct channel amounts:

~~~css
rgb(12, 210, 180)
~~~

### Exercise 10 - Improve the swatch labels

Add a visible label to each color sample and choose text colors that can be read on the sample backgrounds.

~~~html
<p style="background-color: rgb(35, 85, 55);">Sample one</p>
<p style="background-color: rgb(210, 190, 130);">Sample two</p>
~~~

## Coding challenge - Create an RGB mixing board

Build an original static HTML page that teaches a friend how RGB channels mix. Include:

- A page title, one `h1`, and at least three `h2` sections.
- Three swatches for the pure red, green, and blue channels.
- Three swatches for yellow, cyan, and magenta.
- A progression of at least four grays with equal RGB channel values.
- A warm and a cool mixed color with all three channels set to different values.
- Three RGBA swatches using the same base RGB channels and different alpha values.
- A visible label beside each swatch that includes its RGB or RGBA value.
- A readable text color over each dark swatch.
- A short explanation of which channel you changed to create one of your mixed colors.

Use your own palette labels and page wording. Place some transparent swatches over different backgrounds and explain why they appear different. Make sure the page remains understandable without relying on color alone.

## Quick self-check

1. What does each of the three RGB numbers represent?
2. What is the smallest and largest channel value in the numeric form used here?
3. What RGB values make black?
4. What RGB values make white?
5. What do equal RGB channel values create?
6. What does the alpha channel control?
7. Why can the same RGBA background look different in two locations?
8. Does a fully transparent background remove the element from the page?

## Summary

- RGB mixes red, green, and blue light in that order.
- Each numeric channel ranges from `0` to `255`.
- One full channel with two zero channels shows a primary light color.
- Mixing two full channels creates yellow, cyan, or magenta.
- Equal RGB values create a shade of gray. All zero is black, and all 255 is white.
- RGB has 16,777,216 possible combinations using whole-number channels.
- RGBA adds alpha from `0` for transparent to `1` for opaque.
- A transparent color blends with what is behind it.
- A transparent background remains part of the element's box and does not remove the element.
- Add readable labels and text contrast so color is not the only way to understand the page.

| [Previous: Choose Colors for Text, Backgrounds, and Borders](014-choose-colors-for-text-backgrounds-and-borders.md) | [Next: Read and Build Hexadecimal Colors](016-read-and-build-hexadecimal-colors.md) |
| --- | ---: |

## References

- [RGB color values](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/rgb)
