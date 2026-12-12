| [Previous: Mix Red, Green, and Blue into CSS Colors](015-mix-red-green-and-blue-into-css-colors.md) | [Next: Build Color Families with HSL Values](017-build-color-families-with-hsl-values.md) |
| --- | ---: |

# 016 - Read and Build Hexadecimal Colors

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 015

**Core idea:** A hexadecimal color writes red, green, and blue channel values as pairs of base-16 digits. Add a final pair to make a HEXA color with an alpha value for opacity.

## What you will learn

- Read the six digits in a hexadecimal color value.
- Connect each digit pair to its red, green, or blue channel.
- Recognize hexadecimal values for basic colors and shades of gray.
- Convert a hexadecimal channel pair to its decimal value.
- Use the short three-digit color form when it is a valid match.
- Add an alpha pair to create a HEXA color.
- Practice with exercises and a coding challenge.

## What does hexadecimal mean?

Hexadecimal is a number system with sixteen symbols. It uses the digits `0` to `9` and the letters `A` to `F`:

| Hex digit | Decimal value |
| --- | ---: |
| `0` to `9` | `0` to `9` |
| `A` | `10` |
| `B` | `11` |
| `C` | `12` |
| `D` | `13` |
| `E` | `14` |
| `F` | `15` |

The letters can be uppercase or lowercase. For example, `A` and `a` have the same value.

## Read a six-digit color

A full hexadecimal color commonly starts with `#` and then has six digits:

~~~css
#RRGGBB
~~~

The pairs have fixed roles:

- `RR` is the red channel.
- `GG` is the green channel.
- `BB` is the blue channel.

Each pair can range from `00` to `FF`, which is decimal `0` to `255`.

~~~html
<p style="color: #2f6b52;">A deep green sentence.</p>
~~~

For `#2f6b52`, split the digits into pairs: `2f`, `6b`, and `52`. These are the red, green, and blue channel values.

## Understand one hexadecimal pair

Each position in a pair has a place value. The left digit is worth sixteen times its value. The right digit is worth its value by itself.

~~~text
pair value = left digit x 16 + right digit
~~~

For example, hexadecimal `6B` has a left digit of `6` and a right digit of `B`, which equals `11`:

~~~text
6B = 6 x 16 + 11 = 107
~~~

The pair `2F` equals `2 x 16 + 15`, or `47`. The pair `52` equals `5 x 16 + 2`, or `82`. Therefore:

~~~css
#2F6B52 = rgb(47, 107, 82)
~~~

You do not need to convert every color by hand. Knowing how the pairs line up helps you understand what each part changes.

## Recognize the basic colors

Set one pair to `FF` and the other two to `00` to make a pure RGB channel:

~~~html
<p style="background-color: #ff0000;">Red</p>
<p style="background-color: #00ff00;">Green</p>
<p style="background-color: #0000ff;">Blue</p>
~~~

The second pair is the green channel, so `#00ff00` is green. The third pair is blue, so `#0000ff` is blue.

Combining two full channels creates a secondary color:

~~~html
<p style="background-color: #ffff00;">Yellow: red plus green</p>
<p style="background-color: #00ffff;">Cyan: green plus blue</p>
<p style="background-color: #ff00ff;">Magenta: red plus blue</p>
~~~

Black has all three channel pairs set to `00`. White has them set to `FF`:

~~~html
<p style="background-color: #000000; color: white;">Black</p>
<p style="background-color: #ffffff; color: black;">White</p>
~~~

## Make gray by repeating each pair

When the red, green, and blue pairs are equal, the color is a shade of gray:

~~~html
<p style="background-color: #303030; color: white;">Dark gray</p>
<p style="background-color: #707070; color: white;">Medium-dark gray</p>
<p style="background-color: #b0b0b0; color: black;">Medium-light gray</p>
<p style="background-color: #f0f0f0; color: black;">Pale gray</p>
~~~

Increase all three pairs together to make a lighter gray. Lower all three together to make a darker gray.

## Change one channel at a time

In `#286044`, the red pair is `28`, the green pair is `60`, and the blue pair is `44`. Changing just one pair changes that channel while leaving the other two as they were.

~~~html
<p style="background-color: #185044;">Less red</p>
<p style="background-color: #286044;">Starting color</p>
<p style="background-color: #506044;">More red</p>
~~~

These values change the first pair only. Here is a variation that changes the blue pair:

~~~html
<p style="background-color: #286020;">Less blue</p>
<p style="background-color: #286044;">Starting color</p>
<p style="background-color: #286080;">More blue</p>
~~~

The three pairs always keep the same channel order, even when you adjust a color.

## Compare uppercase and lowercase

Hexadecimal letters are not case-sensitive. These values mean the same color:

~~~css
#3cb371
#3CB371
~~~

Choose one letter case and use it consistently in your own page. Lowercase is common in examples, but uppercase is valid too.

## Use the short three-digit form

CSS also accepts a three-digit shorthand when each pair in the six-digit color repeats the same digit. Repeat each shorthand digit to expand it:

~~~text
#RGB becomes #RRGGBB
~~~

For example:

~~~css
#f08 becomes #ff0088
#369 becomes #336699
#abc becomes #aabbcc
~~~

This shortcut only represents colors where both digits in every pair are identical. `#f08` can be shortened because `ff`, `00`, and `88` each repeat a digit. `#fa28c1` cannot use this three-digit shortcut because its pairs are different.

The six-digit form is easier to compare and edit, so it is a good choice while learning.

## Add opacity with HEXA

A HEXA value adds an alpha pair after the red, green, and blue pairs:

~~~css
#RRGGBBAA
~~~

The final `AA` pair controls opacity. The order is important: alpha comes last.

- `00` means fully transparent.
- `80` is approximately half opaque.
- `FF` means fully opaque.

~~~html
<p style="background-color: #e6642880;">Orange with about half opacity</p>
~~~

The first six digits `e66428` describe the RGB color. The final pair `80` controls its opacity. The visible result depends on the background behind the element.

Here is the same orange with different alpha pairs:

~~~html
<p style="background-color: #e6642800;">Alpha 00</p>
<p style="background-color: #e6642833;">Alpha 33</p>
<p style="background-color: #e6642866;">Alpha 66</p>
<p style="background-color: #e6642880;">Alpha 80</p>
<p style="background-color: #e66428cc;">Alpha CC</p>
<p style="background-color: #e66428ff;">Alpha FF</p>
~~~

The six-digit RGB part stays the same. As the last pair increases from `00` toward `FF`, the color becomes more opaque.

## Match common opacity amounts

Each two-digit alpha value represents one of 256 channel settings. These pairs are common approximations for opacity percentages:

| Approximate opacity | Alpha pair |
| ---: | --- |
| 100% | `FF` |
| 90% | `E6` |
| 80% | `CC` |
| 70% | `B3` |
| 60% | `99` |
| 50% | `80` |
| 40% | `66` |
| 30% | `4D` |
| 20% | `33` |
| 10% | `1A` |
| 0% | `00` |

For example, `#28604480` is the color `#286044` at about 50% opacity. These percentage matches are rounded to the nearest practical two-digit value.

## See transparency over different backgrounds

The same HEXA color can look different over a pale background and a dark background:

~~~html
<div style="background-color: #f4eee0; padding: 1rem;">
    <p style="background-color: #28604480;">Half-opaque green over a pale surface</p>
</div>

<div style="background-color: #30343b; color: white; padding: 1rem;">
    <p style="background-color: #28604480;">The same green over a dark surface</p>
</div>
~~~

The color value is identical in both paragraphs, but it blends with a different surface behind it.

When alpha is `00` on a background color, the background paint is invisible. The element remains in the page and keeps its normal layout space.

## Use HEX colors for text, backgrounds, and borders

Hexadecimal values work anywhere CSS accepts a color. In these examples, the CSS declarations are written in the `style` attribute:

~~~html
<h1 style="color: #23533f;">The Courtyard Journal</h1>
<p style="background-color: #f2ead8;">A light page surface.</p>
<p style="border: 2px solid #bd704c;">An outlined note.</p>
~~~

A border declaration includes a width and style along with the color. Adding a color value alone is not enough to create a visible border.

## A hexadecimal palette page

This complete page uses six-digit hexadecimal values for a small palette and one HEXA value for a translucent detail.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Stone and Stem Color Notes</title>
    </head>
    <body style="background-color: #f2efe6; color: #26322a;">
        <main>
            <h1 style="color: #24583f;">Stone and Stem</h1>
            <p>A quiet palette for a fictional neighborhood garden.</p>

            <section>
                <h2>Ground colors</h2>
                <p style="background-color: #d7dfc5;">New leaf: #d7dfc5</p>
                <p style="background-color: #526d52; color: #ffffff;">
                    Garden shade: #526d52
                </p>
            </section>

            <section>
                <h2>Warm details</h2>
                <p style="background-color: #bd704c; color: #ffffff;">
                    Clay: #bd704c
                </p>
                <p style="border: 2px solid #bd704c;">
                    A clay-colored outline.
                </p>
            </section>

            <section style="background-color: #ffffff; padding: 1rem;">
                <h2>Soft overlay</h2>
                <p style="background-color: #526d5280;">
                    Garden shade at about half opacity.
                </p>
            </section>
        </main>
    </body>
</html>
~~~

Every swatch includes a text label. Dark surfaces use light text, and the HEXA example sits on a visible background so its transparency can be seen.

## Practice exercises

Try these in your own HTML file.

### Exercise 1 - Split the pairs

For `#4a8c2f`, write down the red, green, and blue pairs in order.

### Exercise 2 - Find the decimal values

Convert each pair to decimal using `left digit x 16 + right digit`:

1. `2F`
2. `80`
3. `A0`
4. `FF`

### Exercise 3 - Write the basic colors

Write six-digit hexadecimal values for these channel combinations:

1. Pure red: full red, no green or blue.
2. Pure green: full green, no red or blue.
3. Pure blue: full blue, no red or green.
4. Black: all channels off.
5. White: all channels at their maximum.

### Exercise 4 - Create gray steps

Write four hexadecimal colors for increasingly lighter gray. Keep all three channel pairs equal in each value.

### Exercise 5 - Change one channel

Start with `#286044`. Create:

1. A version with less red.
2. A version with more green.
3. A version with more blue.

Change only the requested pair each time.

### Exercise 6 - Expand shorthand

Write the six-digit form for each valid shorthand:

1. `#f08`
2. `#369`
3. `#abc`

Can `#fa28c1` use the same three-digit shortcut? Explain why.

### Exercise 7 - Read the alpha pair

For `#3a75b280`, identify the six-digit color and the alpha pair. About how opaque is the color?

### Exercise 8 - Pick an alpha pair

Choose a two-digit alpha pair for each approximate opacity:

1. Fully transparent.
2. About 20% opaque.
3. About 50% opaque.
4. Fully opaque.

### Exercise 9 - Improve a border

Add a visible 3 pixel solid border using `#426b52` to this paragraph:

~~~html
<p>Save a few seeds for next season.</p>
~~~

### Exercise 10 - Make labels readable

Choose a readable text color for each swatch and add the hexadecimal value as visible text:

~~~html
<p style="background-color: #24432e;">First swatch</p>
<p style="background-color: #ead9a7;">Second swatch</p>
~~~

## Coding challenge - Design a HEX palette card

Create an original single-page color card for a fictional cafe, garden, reading room, or workshop. Include:

- A page title, one `h1`, and at least three `h2` headings.
- At least five swatches, each labeled with its six-digit hexadecimal value.
- A background color, text color, and a visible border using hexadecimal values.
- One gray progression made from equal red, green, and blue pairs.
- One swatch that uses three-digit shorthand and its expanded six-digit equivalent.
- One HEXA color at about 50% opacity over two different backgrounds.
- A short sentence describing what each palette group is meant to communicate.
- Readable text over every dark swatch and a clear label for every color.

Use your own name, colors, and wording. Check the page in a browser and confirm that the transparent color changes appearance over the two surfaces. The labels should still explain the palette without relying on color alone.

## Quick self-check

1. What does each pair in `#RRGGBB` control?
2. Which hexadecimal digits are allowed?
3. What decimal values do `00` and `FF` represent?
4. How do you turn a pair such as `6B` into decimal?
5. What requirement allows a six-digit color to use three-digit shorthand?
6. Where is the alpha pair in `#RRGGBBAA`?
7. What do alpha pairs `00`, `80`, and `FF` mean?
8. Why should a HEXA value be checked over its actual background?

## Summary

- A six-digit hexadecimal color has the form `#RRGGBB`.
- The first pair is red, the second is green, and the third is blue.
- Hexadecimal uses `0` to `9` and `A` to `F`.
- A pair ranges from `00` to `FF`, the same as decimal `0` to `255`.
- Three-digit shorthand repeats each digit, such as `#f08` becoming `#ff0088`.
- A HEXA value has the form `#RRGGBBAA`, with alpha at the end.
- `00` is fully transparent, `80` is about half opaque, and `FF` is fully opaque.
- Transparent colors blend with the background behind them.
- Use visible labels and readable text so color is never the only way to understand a page.

| [Previous: Mix Red, Green, and Blue into CSS Colors](015-mix-red-green-and-blue-into-css-colors.md) | [Next: Build Color Families with HSL Values](017-build-color-families-with-hsl-values.md) |
| --- | ---: |

## References

- [Hexadecimal color values](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color)
