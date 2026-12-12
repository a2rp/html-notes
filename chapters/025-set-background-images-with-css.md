| [Previous: Make Parts of an Image Clickable](024-make-parts-of-an-image-clickable.md) | [Next: Choose Images for Different Screens](026-choose-images-for-different-screens.md) |
| --- | ---: |

# 025 - Set Background Images with CSS

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 024

**Core idea:** A CSS background image decorates an element or page. Use `background-image` to choose the file, then control its repetition, size, position, and scrolling behavior with background properties.

## What you will learn

- Set a background image on one element or the whole page.
- Choose whether the image repeats, fills an area, or stays at its natural size.
- Position a background image and choose how it behaves while scrolling.
- Understand the difference between a CSS background and an informative `<img>`.
- Write image paths that point to the right file from a stylesheet.
- Keep text readable over an image and provide a fallback color.

## Set a background image

The CSS `background-image` property places an image behind an element's content. Add the rule to a stylesheet or a `<style>` block:

~~~html
<style>
    .notice {
        background-image: url("images/soft-paper.jpg");
    }
</style>

<p class="notice">The visitor desk closes at five o'clock.</p>
~~~

The image appears in the background of the paragraph. It does not become a new HTML element and does not push the text out of the way.

You can also put the image directly on an element with an inline `style` attribute:

~~~html
<p style="background-image: url('images/soft-paper.jpg');">
    The visitor desk closes at five o'clock.
</p>
~~~

For a page with several styles, a `<style>` block or external stylesheet is easier to read and update than repeating inline styles.

## Set a background on the whole page

To place a background behind the page content, set it on `body`:

~~~html
<style>
    body {
        background-image: url("images/morning-forest.jpg");
    }
</style>
~~~

The body element spans the page content, so its background can sit behind the page. A background can also belong to a single section, card, banner, or other element.

## Understand the default repeat behavior

If the image is smaller than the element, CSS repeats it horizontally and vertically by default. This can make a small texture fill a larger area:

~~~css
.paper-card {
    background-image: url("images/paper-texture.png");
}
~~~

For a photograph or illustration, repeating usually creates unwanted copies. Turn repetition off with `background-repeat`:

~~~css
.story-banner {
    background-image: url("images/river-valley.jpg");
    background-repeat: no-repeat;
}
~~~

The property also supports `repeat-x` to repeat only from left to right, and `repeat-y` to repeat only from top to bottom:

~~~css
.top-border-pattern {
    background-image: url("images/stitched-line.png");
    background-repeat: repeat-x;
}
~~~

Choose a small repeatable pattern for a tiled background. Use `no-repeat` when one copy of the image should appear.

## Choose how the image fits

The `background-size` property controls the image's size inside its element.

### Cover the whole area with `cover`

`cover` scales the image until the whole element is covered. It preserves the image's proportions, but part of the image can be cropped:

~~~css
.hero {
    min-height: 24rem;
    background-image: url("images/coast-at-dawn.jpg");
    background-repeat: no-repeat;
    background-size: cover;
}
~~~

Use `cover` when filling the area matters more than showing every edge of the image. Check the result at different screen sizes because the crop can change.

### Show the whole image with `contain`

`contain` scales the image until the whole image fits inside the element. It preserves proportions, so some empty space can remain:

~~~css
.map-panel {
    min-height: 20rem;
    background-image: url("images/island-map.png");
    background-repeat: no-repeat;
    background-position: center;
    background-size: contain;
}
~~~

Use `contain` when the whole illustration or diagram needs to stay visible. The element may show its background color around the image.

### Set explicit dimensions

You can set a background image's width and height with lengths or percentages:

~~~css
.badge {
    background-image: url("images/leaf-mark.png");
    background-repeat: no-repeat;
    background-size: 3rem 3rem;
}
~~~

Setting a width and height that do not match the image's proportions can stretch or squash it. `cover` and `contain` preserve proportions and are often easier starting points.

## Position the background

Use `background-position` to choose which part of the image is aligned with the element:

~~~css
.hero {
    min-height: 24rem;
    background-image: url("images/coast-at-dawn.jpg");
    background-repeat: no-repeat;
    background-size: cover;
    background-position: center;
}
~~~

Common values include `left`, `center`, `right`, `top`, and `bottom`. Combine a horizontal and vertical value to set a point such as `left top` or `center bottom`.

When a background uses `cover`, positioning changes which part remains visible after cropping. If the main subject is near the right edge, `right center` may keep it in view:

~~~css
.bird-banner {
    background-image: url("images/heron-by-the-water.jpg");
    background-repeat: no-repeat;
    background-size: cover;
    background-position: right center;
}
~~~

## Choose how the background scrolls

By default, a background image scrolls with the page content. The `background-attachment` property can change this behavior:

~~~css
.scrolling-scene {
    background-image: url("images/clouds-over-hills.jpg");
    background-repeat: no-repeat;
    background-size: cover;
    background-attachment: scroll;
}
~~~

`scroll` is the normal behavior. `fixed` keeps the background positioned relative to the browser viewport as the page scrolls:

~~~css
.fixed-scene {
    background-image: url("images/clouds-over-hills.jpg");
    background-repeat: no-repeat;
    background-size: cover;
    background-attachment: fixed;
}
~~~

Fixed backgrounds can behave differently on touch devices and can affect scrolling comfort. Test them on the devices you support. A fixed background is optional and is not required for `background-size: cover`.

## Set a fallback color

If an image is missing or still loading, a background color can keep the element from becoming blank:

~~~css
.welcome-panel {
    background-color: #243b35;
    background-image: url("images/fern-garden.jpg");
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
}
~~~

The color is visible beneath the image. Choose a color that still works with the text if the image does not load.

## Keep text readable

Text must remain readable over every part of a background image. A plain image can have bright and dark regions, so check the text where it actually appears. One option is to place a solid or partly transparent panel behind the text:

~~~html
<style>
    .hero {
        min-height: 24rem;
        padding: 2rem;
        color: white;
        background-color: #263a35;
        background-image: url("images/fern-garden.jpg");
        background-position: center;
        background-size: cover;
    }

    .hero-copy {
        max-width: 34rem;
        padding: 1rem;
        background-color: rgba(0, 0, 0, 0.68);
    }
</style>

<section class="hero">
    <div class="hero-copy">
        <h1>Find a quieter path</h1>
        <p>Explore shaded walks through the fern garden.</p>
    </div>
</section>
~~~

Do not assume every image has enough contrast for text. Review the image at desktop and mobile sizes and make sure the text stays clear.

## Choose a background or an image element

A CSS background is best for decoration that does not carry essential information. Assistive technology does not read a CSS background as image content, and a background has no `alt` attribute.

Use an `<img>` element when the image itself communicates something important, such as a product photo, a diagram, or a person in a profile. Then provide useful `alt` text as you learned in Chapter 023.

This background can decorate a heading section:

~~~html
<section class="welcome-banner">
    <h1>Northstar Garden</h1>
    <p>A place for slow walks and small discoveries.</p>
</section>
~~~

This image should be an `<img>` because its subject is part of the page content:

~~~html
<figure>
    <img
        src="images/rare-blue-orchid.jpg"
        alt="A blue orchid blooming beside a moss-covered stone"
        width="900"
        height="600"
    >
    <figcaption>The blue orchid blooms near the old fountain.</figcaption>
</figure>
~~~

## Find the right image path

Paths inside `url()` follow the same idea as other relative paths, but the starting point depends on where the CSS is written.

For a `<style>` block in `index.html`, a relative path starts from the HTML page:

~~~html
<style>
    body {
        background-image: url("images/night-garden.jpg");
    }
</style>
~~~

For an external stylesheet at `styles/site.css`, a relative path starts from the stylesheet file:

~~~text
garden-site/
|-- index.html
|-- styles/
|   |-- site.css
|-- images/
    |-- night-garden.jpg
~~~

The CSS path needs to move up from `styles` before entering `images`:

~~~css
body {
    background-image: url("../images/night-garden.jpg");
}
~~~

Check the folder structure and filename if the background does not appear. The browser resolves the path from the stylesheet that contains the rule.

## Stretching is usually a poor fit

You can force an image to fill an element with two percentages:

~~~css
.stretched-banner {
    background-image: url("images/hilltop-house.jpg");
    background-repeat: no-repeat;
    background-size: 100% 100%;
}
~~~

This fills the full area but may distort the image because its width and height can change independently. Prefer `cover` when cropping is acceptable or `contain` when the full image must be visible.

## Exercises

### Exercise 1 - Add a background

Write a CSS rule that uses `images/quiet-lake.jpg` as the background image of `.lake-card`.

### Exercise 2 - Set a page background

Write a rule for `body` that uses `images/morning-sky.jpg` as a background.

### Exercise 3 - Stop repetition

Add the property that prevents `.hero`'s background image from repeating.

### Exercise 4 - Tile horizontally

Write a rule for `.stitched-edge` that repeats `images/stitches.png` only from left to right.

### Exercise 5 - Fill a banner

Set `.banner`'s background to cover the whole element without changing the image's proportions.

### Exercise 6 - Show the entire map

Write the background properties for `.map-card` so its whole map fits inside the card, does not repeat, and stays centered.

### Exercise 7 - Choose a crop position

The main subject is near the right side of a photograph. Write the `background-position` value that keeps that side in view.

### Exercise 8 - Add a fallback color

Write a dark green fallback color for `.forest-panel` behind its image.

### Exercise 9 - Explain the difference

Why might a content image need an `<img>` element instead of a CSS background? Include the role of alternative text in your answer.

### Exercise 10 - Fix a stylesheet path

The stylesheet is `css/main.css`, the image is `images/bridge.jpg`, and the project root contains both folders. Correct this rule:

~~~css
.bridge {
    background-image: url("images/bridge.jpg");
}
~~~

### Exercise 11 - Avoid distortion

An author uses `background-size: 100% 100%` for a portrait photo. Explain what can happen and name a better value if cropping is acceptable.

### Exercise 12 - Set a fixed background

Write a `.sky-panel` rule that has a non-repeating background, covers the panel, and stays fixed while the page scrolls.

### Exercise 13 - Make text readable

Name one change that can make white text readable when parts of its background photo are very bright.

### Exercise 14 - Repair a missing image

List three things to check when the background image does not show.

### Exercise 15 - Select the correct image technique

Choose a CSS background or an `<img>` element for each item and explain why:

1. A decorative color texture behind a card.
2. A photo that identifies the plant being described.
3. A background scene behind a page title.
4. A chart that contains the only display of important data.

## Coding challenge - Design the Mistwood Welcome Page

Create an original welcome page for **Mistwood Reserve**. Use a background image to set the mood while keeping the title and introduction easy to read.

Include:

- A page title and an original welcome message.
- A background image on a banner or one clear page section.
- A suitable fallback background color.
- `background-repeat: no-repeat` for the large scene image.
- A `background-size` choice that fits your design.
- A `background-position` value that keeps the important part of the image visible.
- A readable text panel on top of the image.
- One meaningful content image made with `<img>` and descriptive `alt` text.
- An external stylesheet with a correct relative image path.
- A layout check at both a wide and narrow browser width.

Use an original or properly licensed image and keep it in your project. If the image fails to load, the fallback color and page text should still make the page usable.

## Quick self-check

1. Which CSS property sets a background image?
2. Where does a CSS background appear in relation to an element's content?
3. What happens by default when a background image is smaller than its element?
4. What does `background-repeat: no-repeat` do?
5. What does `background-size: cover` do to the image?
6. When is `contain` a better choice than `cover`?
7. What does `background-position` control?
8. What does `background-attachment: fixed` change?
9. From which file is a relative `url()` path resolved?
10. Why should important image content use an `<img>` element?

## Summary

- Use CSS `background-image` for decoration on an element or page.
- Use `background-repeat` to control whether and how a background tiles.
- Use `cover` to fill an area while preserving proportions, and `contain` to show the whole image.
- Use `background-position` to choose which part of an image is visible.
- A fallback color and readable text help when an image is missing or has low contrast.
- Relative image paths in an external stylesheet start from that stylesheet's folder.
- Use `<img>` with useful `alt` text when the image carries important information.
- Test the background at different sizes and avoid stretching that distorts the image.

| [Previous: Make Parts of an Image Clickable](024-make-parts-of-an-image-clickable.md) | [Next: Choose Images for Different Screens](026-choose-images-for-different-screens.md) |
| --- | ---: |

## References

- [CSS background images](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image)
