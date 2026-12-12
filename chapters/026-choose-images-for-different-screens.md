| [Previous: Set Background Images with CSS](025-set-background-images-with-css.md) | [Next: Give Your Site a Recognizable Tab Icon](027-add-a-favicon-to-your-page.md) |
| --- | ---: |

# 026 - Choose Images for Different Screens

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 025

**Core idea:** The `<picture>` element gives the browser a choice of image sources. The browser checks the source options and uses the first one that matches its conditions, with an `<img>` element as the required fallback.

## What you will learn

- Put image source choices inside a `<picture>` element.
- Use the required `<img>` fallback and write alternative text there.
- Offer a different image crop for different viewport sizes.
- Offer modern file formats with a fallback format.
- Understand how `media`, `type`, and `srcset` guide the browser's choice.
- Choose between `<picture>` and a regular `<img>` element.

## Why offer more than one image?

Some images need different versions for different situations. A wide landscape crop may work well on a large screen, while a tighter crop may work better on a phone. A browser may also support a newer image format that is smaller than a more widely supported format.

The `<picture>` element groups those alternatives. It does not display a separate picture box on its own. It provides choices for the `<img>` element inside it.

## Learn the basic structure

A `<picture>` contains one or more `<source>` elements followed by an `<img>` element:

~~~html
<picture>
    <source srcset="images/coast-wide.webp" type="image/webp">
    <img
        src="images/coast-wide.jpg"
        alt="A footpath following the coast above a calm sea"
        width="1200"
        height="800"
    >
</picture>
~~~

The browser checks the `<source>` options and uses one it can display. If no source option matches or can be used, the browser displays the `<img>` file from `src`.

Keep the `<img>` as the last child of `<picture>`. It provides the fallback image and the `alt` text. The `picture` and `source` elements do not replace the image description.

## Understand the `source` element

The `<source>` element is an empty element. It does not have a closing tag. Its `srcset` attribute names an image file that the browser may use:

~~~html
<picture>
    <source srcset="images/morning-garden.webp" type="image/webp">
    <img
        src="images/morning-garden.jpg"
        alt="Sunlight falling across a garden path"
    >
</picture>
~~~

In this example, the browser can use the WebP source when supported. Otherwise, it can use the JPEG in `img src`.

## Offer different formats

You can list several format choices. Put the preferred option first and keep a broadly supported image in the fallback `<img>`:

~~~html
<picture>
    <source srcset="images/fern-detail.avif" type="image/avif">
    <source srcset="images/fern-detail.webp" type="image/webp">
    <img
        src="images/fern-detail.jpg"
        alt="Small fern leaves unfurling beside a mossy stone"
        width="900"
        height="600"
    >
</picture>
~~~

The `type` value tells the browser which file format the source uses. A browser that does not support a format can skip that option and check the next one. The final `<img>` remains the fallback.

The image alternatives should show the same meaningful content. Only the file format should change in this example.

## Show a different crop at a smaller width

Use the `media` attribute when the image composition should change at a viewport size. The first matching source is used. If none match, the browser uses the fallback `<img>`:

~~~html
<picture>
    <source
        media="(max-width: 40rem)"
        srcset="images/market-stall-close.jpg"
    >
    <img
        src="images/market-stall-wide.jpg"
        alt="A flower stall beside a stone lane"
        width="1200"
        height="800"
    >
</picture>
~~~

The small-screen source shows a closer composition when the viewport is at most `40rem` wide. At larger widths, the browser uses the wide image in `img src`.

The `media` value is a CSS media condition. It checks the browser viewport, not the width of a card or another container around the image.

## Add more than one screen condition

Put the narrowest condition first, then wider conditions, and keep a default image in `<img>`:

~~~html
<picture>
    <source
        media="(max-width: 35rem)"
        srcset="images/alpine-lake-small.jpg"
    >
    <source
        media="(max-width: 60rem)"
        srcset="images/alpine-lake-medium.jpg"
    >
    <img
        src="images/alpine-lake-large.jpg"
        alt="A turquoise lake beneath a row of high mountains"
        width="1400"
        height="900"
    >
</picture>
~~~

The browser checks the options in order. A viewport up to `35rem` uses the small image. A wider viewport up to `60rem` uses the medium image. Wider viewports use the fallback image.

Order matters when conditions overlap. Put the more specific or narrower condition before a broader one so it gets a chance to match first.

## Combine a format and a screen condition

A source can include both `media` and `type`:

~~~html
<picture>
    <source
        media="(max-width: 40rem)"
        srcset="images/harbor-close.webp"
        type="image/webp"
    >
    <source
        media="(max-width: 40rem)"
        srcset="images/harbor-close.jpg"
        type="image/jpeg"
    >
    <img
        src="images/harbor-wide.jpg"
        alt="Small boats resting in the harbor at sunrise"
        width="1200"
        height="800"
    >
</picture>
~~~

The browser checks whether the source's media condition matches and whether it can display that type. If a small-screen format is unavailable, it can try the next matching source. The `<img>` provides the wide image when the small-screen choices do not apply.

Keep the list easy to follow. Add only alternatives that solve a real need, such as a different crop or a format choice.

## Keep the image responsive

The `<picture>` element selects the source. CSS still controls how the chosen image fits the page:

~~~html
<style>
    .feature-picture img {
        display: block;
        width: 100%;
        height: auto;
    }
</style>

<picture class="feature-picture">
    <source
        media="(max-width: 40rem)"
        srcset="images/quiet-cove-close.jpg"
    >
    <img
        src="images/quiet-cove-wide.jpg"
        alt="A quiet cove between two green headlands"
        width="1200"
        height="800"
    >
</picture>
~~~

`width: 100%` lets the selected image fill the available width. `height: auto` preserves that file's proportions. Check every alternative because different crops may have different proportions.

## Write one useful alternative description

Put the image's `alt` text on the fallback `<img>`, not on `<picture>` or `<source>`:

~~~html
<picture>
    <source
        media="(max-width: 40rem)"
        srcset="images/red-kite-close.jpg"
    >
    <img
        src="images/red-kite-sky.jpg"
        alt="A red kite circling above an open marsh"
    >
</picture>
~~~

Both alternatives show the same bird, so one description fits either crop. If the alternative images communicate different facts, reconsider the choices or provide the needed information in nearby text.

## Choose between `<picture>` and `<img>`

Use a regular `<img>` when one image works for every screen and format. Use `<picture>` when the browser should choose among separate files because the crop, composition, or format differs.

| Need | Useful starting point |
| --- | --- |
| One image for all visitors | `<img src="..." alt="...">` |
| Different crop at a viewport width | `<picture>` with `source media` |
| Same image in alternative formats | `<picture>` with `source type` and a fallback `<img>` |
| Several sizes of the same image for the browser to choose from | `srcset` and `sizes` on `<img>` |

The last case usually uses `srcset` and `sizes` on the `<img>` element. Use `<picture>` when you need more direct control over format or art direction.

## Check paths and source order

Image paths in `srcset` are resolved from the HTML document, just like the `src` path on an `<img>` element:

~~~html
<picture>
    <source
        media="(max-width: 40rem)"
        srcset="assets/portrait-crop.jpg"
    >
    <img
        src="assets/landscape-crop.jpg"
        alt="A gardener carrying a basket through a greenhouse"
    >
</picture>
~~~

Use matching file names and letter case. The browser cannot display a source file that is missing, even if its `type` is correct.

## Common `<picture>` problems

| Problem | Why it happens | What to check |
| --- | --- | --- |
| No image appears | A path is incorrect or the fallback `src` is missing. | Check every path and keep an `<img>` with `src` inside `<picture>`. |
| The expected image does not appear | A path is broken or a different source was selected. | Check each `srcset` path and the fallback `src`. |
| The mobile crop is used on desktop | A media condition is too broad or in the wrong order. | Review viewport conditions from narrow to wide. |
| A source format is skipped | The `type` value does not match the actual file format. | Check the file and its MIME type value. |
| The image has no text alternative | The `alt` attribute is missing from the fallback `<img>`. | Add `alt` to the `<img>` element. |
| A crop looks stretched | CSS forces a height that does not fit the selected image. | Use `height: auto` or choose a deliberate crop rule. |

## Exercises

### Exercise 1 - Add a fallback image

Write a `<picture>` element with one fallback `<img>` for `images/old-town.jpg`. Give it useful `alt` text.

### Exercise 2 - Match a modern format

Add a WebP source for `images/old-town.webp` before a JPEG fallback. Include the correct `type` value.

### Exercise 3 - Find the format error

The source points to a JPEG file but declares `image/webp`. Correct the `type` value.

~~~html
<source srcset="images/old-town.jpg" type="image/webp">
~~~

### Exercise 4 - Choose a phone image

Write a source that uses `images/close-garden.jpg` when the viewport is no wider than `42rem`.

### Exercise 5 - Add a desktop fallback

Complete a picture so it shows `images/market-wide.jpg` by default and uses `images/market-close.jpg` at widths up to `40rem`.

### Exercise 6 - Put conditions in order

Order these viewport conditions from narrowest to widest: `(max-width: 70rem)`, `(max-width: 35rem)`, `(max-width: 50rem)`.

### Exercise 7 - Explain fallback behavior

What does the browser use if none of the `<source>` options match?

### Exercise 8 - Place the alternative text

In a `<picture>` element, which element should contain the `alt` attribute?

### Exercise 9 - Make the selected image responsive

Write a CSS rule for `.responsive-photo` that fills its container width and keeps its height proportional.

### Exercise 10 - Fix a missing fallback

What is missing from this structure, and why is it needed?

~~~html
<picture>
    <source srcset="images/autumn-woods.webp" type="image/webp">
</picture>
~~~

### Exercise 11 - Select picture or img

Choose `<picture>` or `<img>` for each situation and explain why:

1. The same logo image is used at all screen sizes.
2. A landscape photo needs a different crop on a narrow screen.
3. A WebP file should be offered with a JPEG fallback.

### Exercise 12 - Check an art direction description

Two files show the same mountain, one wide and one tightly cropped. Write one `alt` description that works for both.

### Exercise 13 - Correct a path

The HTML file contains the `<picture>` and the image is in an `assets` folder beside it. Correct this source path:

~~~html
<source srcset="portrait.jpg">
~~~

### Exercise 14 - Combine media and type

Write a source that offers `images/garden-small.webp` for widths up to `40rem` and identifies the file as WebP.

### Exercise 15 - Find the sizing problem

An image is styled with `width: 100%` and `height: 20rem`, and the mobile crop looks stretched. What CSS change could preserve the selected file's natural proportions?

## Coding challenge - Build the Four Seasons Gallery

Create an original photo gallery for **Four Seasons Farm**. Let the browser select an image version that fits the viewport or its supported format, while keeping a complete fallback for every picture.

Include:

- A page heading and a short original introduction.
- At least three `<picture>` elements.
- One example that uses `media` to select a different crop for a narrow viewport.
- One example that offers an alternative image format with a JPEG fallback.
- A meaningful `alt` description on every fallback `<img>`.
- A working `src` on every fallback `<img>`.
- CSS that lets each selected image fit its container without distortion.
- File paths that match your project folders.
- A test at narrow and wide viewport sizes.

Use original or properly licensed image files. Keep each set of alternatives focused on the same subject unless nearby text explains the change. Verify that the fallback appears when no source condition matches and that each crop remains clear at its intended size.

## Quick self-check

1. What is the job of the `<picture>` element?
2. Which element provides the fallback image?
3. Where does the `alt` attribute belong?
4. What does `srcset` name?
5. What does `media` let a source check?
6. What does a source's `type` value describe?
7. In what order does the browser check source options?
8. When is `<picture>` more useful than a single `<img>`?
9. From which file are image paths resolved?
10. How can CSS keep a selected image proportional?

## Summary

- Use `<picture>` to group alternative image sources for one image content area.
- Put `<source>` choices before the fallback `<img>`.
- Use `media` to choose an image for a viewport condition and `type` to offer a file format.
- The browser checks source options in order and falls back to the `img src` when none can be used.
- Put useful `alt` text on the fallback `<img>`.
- Use a regular `<img>` when one source is enough, and `<picture>` when you need art direction or format choices.
- Test every source path, crop, and viewport size.

| [Previous: Set Background Images with CSS](025-set-background-images-with-css.md) | [Next: Give Your Site a Recognizable Tab Icon](027-add-a-favicon-to-your-page.md) |
| --- | ---: |

## References

- [picture element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture)
