| [Previous: Make Clear Actions with HTML Buttons](048-make-clear-actions-with-html-buttons.md) | [Next: Add Useful Interactions with HTML Scripts](050-add-useful-interactions-with-html-scripts.md) |
| --- | ---: |

# 049 - Show Another Page with HTML Iframes

**Main idea:** Use an iframe to display a separate HTML document inside the current page, and give the frame a useful title and a layout that works on small screens.

**Prerequisites:** Chapters 001 to 048

## What is an iframe?

An iframe is a frame inside a page that can load another document. The name comes from "inline frame". The `<iframe>` element needs an opening tag and a closing tag.

~~~html
<iframe src="garden-map.html" title="Map of the community garden"></iframe>
~~~

The `src` attribute tells the browser which document to load. This example expects a file named `garden-map.html` next to the page containing the iframe.

Use an iframe when a separate document or service needs to appear inside your page. For a normal link to another page, use an `<a>` element instead.

## Give each frame a descriptive title

Add a `title` attribute that tells someone using a screen reader what the frame contains. A useful title describes the content, not just the element.

~~~html
<iframe
    src="garden-map.html"
    title="Interactive map of the garden paths and entrances">
</iframe>
~~~

Avoid vague titles such as `frame`, `iframe`, or `embedded content`. If there are several frames on a page, give each one a different title.

~~~html
<iframe src="garden-map.html" title="Garden path map"></iframe>
<iframe src="visit-hours.html" title="Garden opening hours"></iframe>
~~~

The title does not change the embedded page. It labels the frame in the surrounding page.

## Set a starting size

The `width` and `height` attributes set the iframe's initial size in CSS pixels.

~~~html
<iframe
    src="garden-map.html"
    width="640"
    height="420"
    title="Map of the community garden">
</iframe>
~~~

This fixed size may be too wide for a phone. CSS can let the frame use its container's width instead.

~~~html
<iframe
    class="garden-map"
    src="garden-map.html"
    title="Map of the community garden">
</iframe>
~~~

~~~css
.garden-map {
    display: block;
    width: 100%;
    max-width: 42rem;
    aspect-ratio: 4 / 3;
    border: 0;
}
~~~

The width can shrink with its container, and `aspect-ratio` keeps the frame's shape. Choose an aspect ratio that suits the content. A map may need a taller shape than a video.

## Make an embedded video fit its container

Video players are often wide. A 16:9 aspect ratio is a common starting shape for a video frame.

~~~html
<div class="video-frame">
    <iframe
        src="https://media.example.com/embed/garden-tour"
        title="Video tour of the community garden"
        loading="lazy">
    </iframe>
</div>
~~~

~~~css
.video-frame {
    width: 100%;
    max-width: 48rem;
    aspect-ratio: 16 / 9;
}

.video-frame iframe {
    display: block;
    width: 100%;
    height: 100%;
    border: 0;
}
~~~

`media.example.com` is a placeholder domain. Replace it with the embed URL supplied by the video provider. A regular watch-page URL may not work as an iframe source. Some sites prevent their pages from being embedded, so use the provider's supported embed option.

## Add a border with CSS

You can style an iframe's border with CSS just like other elements.

~~~html
<iframe
    class="framed-schedule"
    src="visit-hours.html"
    title="Garden opening hours">
</iframe>
~~~

~~~css
.framed-schedule {
    width: 100%;
    min-height: 18rem;
    border: 2px solid #54634d;
    border-radius: 0.75rem;
}
~~~

Set the border in CSS so the design is easy to adjust and stays separate from the document structure.

## Load an iframe only when it is near the screen

The `loading="lazy"` attribute lets a browser delay loading an iframe until it is close to the visible part of the page. This can help when a page has embeds farther down.

~~~html
<iframe
    src="garden-map.html"
    title="Map of the community garden"
    loading="lazy">
</iframe>
~~~

Do not lazy-load an iframe that is essential to the first screen if the delay would make the page harder to use. The browser decides the exact moment to begin loading.

## Let a link load inside a named frame

An iframe can have a `name`. A link can use that name in its `target` attribute to load its destination inside the frame.

~~~html
<iframe
    src="garden-map.html"
    name="garden-panel"
    title="Selected garden information">
</iframe>

<nav aria-label="Garden information">
    <a href="garden-map.html" target="garden-panel">View the map</a>
    <a href="visit-hours.html" target="garden-panel">View opening hours</a>
</nav>
~~~

The link's `target` value must match the iframe's `name`. Use link text that makes the destination clear. If this behavior makes the page confusing, use ordinary links that open the documents in the main browsing area instead.

## Understand where the embedded page comes from

An iframe can load a file from the same project or a page from another website.

~~~html
<!-- A file in the same site -->
<iframe src="visitor-guide.html" title="Visitor guide"></iframe>

<!-- A page hosted by another service -->
<iframe
    src="https://media.example.com/embed/lesson-2"
    title="Lesson about local plants">
</iframe>
~~~

The owner of an external site can block embedding. The browser may show an error or leave the frame empty if the URL is wrong, the network is unavailable, or the site's security rules do not allow framing. You cannot make another site allow embedding by changing your own iframe's CSS.

External content also comes from another provider. Only embed services you trust, and consider whether visitors expect that service to load on your page.

## Add sandbox restrictions carefully

The `sandbox` attribute applies restrictions to the embedded document. An empty `sandbox` value applies a strong set of restrictions.

~~~html
<iframe
    src="public-notice.html"
    title="Public garden notice"
    sandbox>
</iframe>
~~~

Restrictions can prevent scripts, form submissions, popups, and other behavior inside the frame. This can improve isolation for content you do not fully control, but it can also stop a page from working. Only add specific permissions when you understand why the embedded content needs them and trust its source.

The sandbox is for the embedded document. It does not replace safe handling of the rest of your website.

## Know what an iframe can and cannot do

An iframe contains a separate document. Its content has its own page structure and can scroll independently if it is larger than its frame.

- A heading inside the frame belongs to the embedded document, not the surrounding page's heading structure.
- CSS on the parent page does not normally style the inside of a different website's frame.
- Browser security rules normally prevent a page from freely reading or changing another website's frame content.
- A link is simpler when visitors only need to open another document.
- An image element is the right choice for a picture, and a video element can play a video file directly.

Do not add an iframe just to place a normal image, a local video, or a link on the page.

## Full example: a local visitor guide panel

This page lets a visitor open either a local map page or a local hours page in a named frame.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Plan a Garden Visit</title>
        <style>
            body {
                font-family: Arial, sans-serif;
                line-height: 1.5;
                margin: 2rem auto;
                max-width: 48rem;
                padding: 0 1rem;
            }

            nav {
                display: flex;
                flex-wrap: wrap;
                gap: 1rem;
                margin-block: 1rem;
            }

            .guide-panel {
                border: 2px solid #54634d;
                border-radius: 0.75rem;
                height: 28rem;
                width: 100%;
            }
        </style>
    </head>
    <body>
        <main>
            <h1>Plan a Garden Visit</h1>
            <p>Choose a guide to show in the panel.</p>

            <nav aria-label="Visitor guides">
                <a href="garden-map.html" target="visitor-guide">Garden map</a>
                <a href="visit-hours.html" target="visitor-guide">Opening hours</a>
            </nav>

            <iframe
                class="guide-panel"
                src="garden-map.html"
                name="visitor-guide"
                title="Selected garden visitor guide">
            </iframe>
        </main>
    </body>
</html>
~~~

The page needs `garden-map.html` and `visit-hours.html` files for the links to load real content. The iframe title describes the changing panel without relying on its current page name.

## Common mistakes

- Leaving out the `title` attribute.
- Giving several frames the same unhelpful title.
- Using a regular video watch URL instead of an embed URL.
- Assuming every external site permits its pages to be framed.
- Giving a frame a fixed width that causes horizontal scrolling on phones.
- Forgetting the link `target` must match the iframe `name`.
- Styling the outer iframe and expecting to change another website's inner page.
- Using an iframe for an image or video file that a regular HTML element can display.
- Adding `sandbox` without checking which features the embedded page needs.
- Embedding third-party content without considering visitor privacy or trust.

## Exercises

1. Add an iframe that loads a local file named `garden-map.html`.
2. Write a descriptive `title` for a frame showing an interactive map.
3. Add width and height attributes to an iframe, then explain their units.
4. Write CSS that makes an iframe use the full width of its container and keeps a 4:3 shape.
5. Add a CSS border to an iframe without using an inline style attribute.
6. Add `loading="lazy"` to an iframe that appears below the main content.
7. Create a frame with `name="guide-panel"` and a link that loads `visit-hours.html` inside it.
8. Describe two reasons an external page might not appear inside an iframe.
9. Explain why a frame needs a descriptive title even when its content has a visible heading.
10. Add the `sandbox` attribute to an iframe and name two kinds of behavior it may restrict.
11. Choose between an iframe, a link, an image, and a video element for four different page needs.
12. Find a fixed-width iframe that overflows a phone screen and update its CSS.
13. Add two iframes to a page and give each one a unique title.
14. Explain why an iframe is a separate document from the page that contains it.

## Coding challenges

### Challenge 1 - Local garden map panel

Create an HTML page with a heading, short instructions, and a responsive iframe that loads a local `garden-map.html` file. Give the iframe a descriptive title and style it with a visible border.

### Challenge 2 - Responsive lesson embed

Create a video area with a 16:9 aspect ratio. Use a placeholder embed URL, a title that describes the lesson, and lazy loading. Add CSS so the iframe fills the video area without horizontal scrolling.

### Challenge 3 - Visitor guide switcher

Add an iframe named `visitor-guide`. Add links that load `garden-map.html` and `visit-hours.html` into that frame. Make the link labels clear even when read without the surrounding paragraph.

### Challenge 4 - Compare a link and an embed

Create a section that includes an iframe for a supported external document and a regular link to the same provider's page. Add one sentence explaining when a visitor might prefer to open the page directly.

### Challenge 5 - Review a third-party frame

Make a checklist for a proposed external iframe. Include its source, title, responsive size, loading choice, whether the provider permits embedding, whether sandbox restrictions are appropriate, and what information visitors should know about the embedded service.

## Quick review

- `<iframe>` displays another document inside the current page.
- Use `src` to choose the document and `title` to describe the frame.
- Use HTML dimensions or responsive CSS to set a usable size.
- `loading="lazy"` can delay loading an iframe lower on the page.
- A link can target a frame by matching its `target` to the iframe's `name`.
- External sites can block embedding and control their own frame content.
- `sandbox` restricts embedded behavior and can also prevent features from working.
- Use an iframe only when a separate document needs to appear inside the page.

| [Previous: Make Clear Actions with HTML Buttons](048-make-clear-actions-with-html-buttons.md) | [Next: Add Useful Interactions with HTML Scripts](050-add-useful-interactions-with-html-scripts.md) |
| --- | ---: |

## References

- [iframe element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe)
