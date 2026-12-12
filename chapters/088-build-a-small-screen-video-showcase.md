| [Previous: Build a Field Recording Listening Room](087-build-a-field-recording-listening-room.md) | [Next: Build the Afterdark Observatory Media Guide](089-build-the-afterdark-observatory-media-guide.md) |
| --- | ---: |

# 088 - Build a Small-Screen Video Showcase

**Main idea:** Embed a YouTube video in a web page with an `<iframe>`. Use the video's ID in an embed URL, give the frame a meaningful title, size it for different screens, and let visitors choose when to play.

**Prerequisites:** Chapters 001 to 087

## A video showcase for a walking route

Imagine a page introducing the Greywater Coast walking route. It has a short video showing the shoreline, a heading, and a description. YouTube hosts the video, and an HTML `<iframe>` places the YouTube player inside our page.

An iframe creates a nested browsing area. It can display a page or player from another website. For YouTube, the iframe's `src` uses an embed URL that includes the video's ID.

```html
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="Greywater Coast walking route"
    allowfullscreen>
</iframe>
```

Replace `VIDEO_ID` with the ID of a video that can be embedded. The placeholder itself is not a playable video. The example dimensions use a 16:9 shape: 560 by 315.

## Find a video ID and make an embed URL

A normal YouTube watch link can look like this:

```text
https://www.youtube.com/watch?v=VIDEO_ID
```

The part after `v=` is the video ID. A short link can look like this:

```text
https://youtu.be/VIDEO_ID
```

For an iframe, use the embed path:

```text
https://www.youtube.com/embed/VIDEO_ID
```

Do not paste the full watch page URL into the iframe `src`. Put the ID after `/embed/`. A video owner or account setting can disable embedding, so a valid-looking URL does not guarantee that the player can be shown on another site.

## Add an iframe title and a link

Give each iframe a `title` that describes the embedded content. Screen readers can use this title to identify the frame. Add a nearby link to the video too, so visitors can open it directly if the embed does not load or they prefer YouTube's own page.

```html
<section aria-labelledby="route-film-title">
    <h2 id="route-film-title">Walk the Greywater Coast</h2>
    <p>A short film follows the path from the old pier to the lighthouse.</p>

    <iframe
        width="560"
        height="315"
        src="https://www.youtube.com/embed/VIDEO_ID"
        title="Walk the Greywater Coast from the pier to the lighthouse"
        allowfullscreen>
    </iframe>

    <p>
        <a href="https://www.youtube.com/watch?v=VIDEO_ID">
            Watch the Greywater Coast film on YouTube
        </a>
    </p>
</section>
```

The iframe's title should name the embedded video, not repeat a generic phrase such as "video player". The heading and description give the video context in the page.

## Keep the player inside a narrow screen

Fixed `width` and `height` attributes give an iframe an initial size, but a fixed width can overflow a small screen. Use a wrapper with a 16:9 aspect ratio and let the iframe fill it:

```html
<div class="video-frame">
    <iframe
        src="https://www.youtube.com/embed/VIDEO_ID"
        title="Greywater Coast walking route"
        allowfullscreen>
    </iframe>
</div>
```

```css
.video-frame {
    width: 100%;
    aspect-ratio: 16 / 9;
}

.video-frame iframe {
    display: block;
    width: 100%;
    height: 100%;
    border: 0;
}
```

The wrapper takes the available width, and `aspect-ratio` calculates a matching height. The iframe fills that box. This keeps the player from spilling out of a narrow content column.

If you have not learned CSS yet, the width and height attributes still help set a player size. This responsive example uses CSS from earlier chapters.

## Add a starting time

The `start` query parameter requests a starting point in seconds. This example asks the video to begin around 45 seconds:

```html
<iframe
    src="https://www.youtube.com/embed/VIDEO_ID?start=45"
    title="Greywater Coast route, starting near the lighthouse"
    allowfullscreen>
</iframe>
```

Starting at a time is useful when a page discusses a particular moment. The value is a number of seconds, not a timestamp like `00:00:45`. The player may begin at a nearby key frame rather than the exact second.

## Add player options carefully

YouTube embed URLs can include query parameters that request player behavior. Add the first parameter with `?`, then separate later parameters with `&`. In HTML source, write `&amp;` between parameters:

```html
<iframe
    src="https://www.youtube.com/embed/VIDEO_ID?start=45&amp;controls=1"
    title="Greywater Coast route starting at 45 seconds"
    allowfullscreen>
</iframe>
```

The browser parses `&amp;` as an ampersand in the URL. Keep parameter names and values in the `src` URL, not as extra attributes on `<iframe>`.

Some useful examples:

| Parameter | Example | Purpose |
| --- | --- | --- |
| `start` | `start=45` | Request playback from around 45 seconds |
| `controls` | `controls=1` | Show the player controls |
| `controls` | `controls=0` | Hide the player controls |
| `mute` | `mute=1` | Start with the sound muted |
| `autoplay` | `autoplay=1` | Request automatic playback |
| `loop` | `loop=1` | Request that playback repeats |

Parameters are requests to the embedded player, and its behavior can depend on browser policies and player changes. Keep controls visible for ordinary videos. Avoid autoplay because unexpected movement or sound can interrupt visitors. If a muted preview is genuinely useful, still make the video easy to pause and do not make it the only way to get important information.

## Understand looping and playlists

For a single video, looping commonly uses both `loop=1` and a `playlist` parameter containing that same video ID:

```html
<iframe
    src="https://www.youtube.com/embed/VIDEO_ID?playlist=VIDEO_ID&amp;loop=1"
    title="Greywater Coast ambient loop"
    allowfullscreen>
</iframe>
```

You can also provide a playlist ID as part of an embed URL when you want a group of videos. A playlist ID is not necessarily the same as an individual video ID. Use the correct ID for the content you intend to show.

Looping can make a short ambient clip repeat, but do not use it for instructional or story content without a clear reason. Visitors should be able to tell when the video will continue repeating.

## Choose the player permissions

The `allow` attribute can specify browser features an embedded player may use. For example, YouTube may need permission for playback-related features:

```html
<iframe
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="Greywater Coast walking route"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen>
</iframe>
```

Only include permissions needed for your chosen embed. `allowfullscreen` lets a visitor expand the player to fullscreen. The exact feature list can depend on the provider's current embed code and the features you use.

## Delay loading an off-screen video

An iframe can load content from another site. If a video appears far down a long page, `loading="lazy"` asks the browser to wait until the frame is near the viewport before loading it:

```html
<iframe
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="Greywater Coast route from the lighthouse"
    loading="lazy"
    allowfullscreen>
</iframe>
```

Lazy loading can reduce work when a visitor never scrolls to the video. It is a browser hint, not an exact schedule. For an important video at the top of a page, decide whether delaying it is helpful.

## Use the privacy-enhanced embed host

YouTube provides a privacy-enhanced embed host at `www.youtube-nocookie.com`. It can reduce cookie use before a visitor interacts with the embedded video, but it does not mean that an embed makes no network connection or collects no data.

```html
<iframe
    src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
    title="Greywater Coast walking route"
    loading="lazy"
    allowfullscreen>
</iframe>
```

An embedded player contacts a third-party service. Consider whether that is appropriate for your site, explain external media when useful, and check the provider's current privacy choices. A link to the video is a simpler alternative when you do not need an embedded player.

## Build a complete video showcase

This page combines a clear title, description, responsive wrapper, iframe title, direct link, and transcript summary. Replace `VIDEO_ID` with an embeddable video ID. Add the CSS to a stylesheet or a `<style>` element in the document head.

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Greywater Coast Film Room</title>
    <style>
        .video-frame {
            width: 100%;
            max-width: 800px;
            aspect-ratio: 16 / 9;
        }

        .video-frame iframe {
            display: block;
            width: 100%;
            height: 100%;
            border: 0;
        }
    </style>
</head>
<body>
    <main>
        <h1>Greywater Coast Film Room</h1>
        <p>A short visual guide to the cliff path and harbor.</p>

        <section aria-labelledby="film-title">
            <h2 id="film-title">From harbor to lighthouse</h2>
            <p>Follow the path past the sea wall and up to the lighthouse.</p>

            <div class="video-frame">
                <iframe
                    src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
                    title="Walk from the Greywater harbor to the lighthouse"
                    loading="lazy"
                    allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; web-share"
                    allowfullscreen>
                </iframe>
            </div>

            <p>
                <a href="https://www.youtube.com/watch?v=VIDEO_ID">
                    Open the film on YouTube
                </a>
            </p>

            <h3>What the film shows</h3>
            <p>
                The film begins beside the harbor, follows a stone path along
                the cliffs, and ends with a view of the lighthouse.
            </p>
        </section>
    </main>
</body>
</html>
```

The short summary helps visitors decide whether the film is relevant. For detailed spoken content, captions or a transcript may also be needed. This is especially important if the video communicates information that is not available in the surrounding page.

## Troubleshoot an embed

If an iframe is blank or shows an error, check these items:

- Is `VIDEO_ID` replaced with the real ID and free of extra characters?
- Does `src` use `/embed/VIDEO_ID` rather than a watch page URL?
- Is the video available to the public and allowed to be embedded?
- Is the page online and able to connect to YouTube?
- Is the iframe large enough to see?
- Does the browser console or provider player show a specific restriction?
- Did the HTML escape parameter separators as `&amp;`?
- Is a content security policy blocking frames from the provider?

An iframe can be syntactically valid and still fail because of video privacy settings, regional availability, network restrictions, or provider restrictions. Keep a direct video link near the embed as a useful alternative.

## Common mistakes to avoid

- Using a YouTube watch URL in `src` instead of an embed URL.
- Forgetting to replace the example `VIDEO_ID`.
- Giving the iframe no `title` or using the same vague title for every video.
- Setting a fixed player width that overflows a narrow screen.
- Hiding player controls without providing another clear way to control playback.
- Autoplaying sound or motion as soon as a page opens.
- Assuming `loading="lazy"` guarantees an exact load time.
- Assuming a privacy-enhanced host prevents all third-party requests or data use.
- Embedding a video that its owner has not allowed to be embedded.
- Omitting a direct link or relevant text alternative.

## Exercises

1. Which HTML element places a YouTube player inside a page?
2. What part of a standard watch URL identifies the video?
3. Convert `https://www.youtube.com/watch?v=VIDEO_ID` into an embed URL.
4. Why is the placeholder `VIDEO_ID` not enough to play a video?
5. Write an iframe with a width of 560, height of 315, and a meaningful title.
6. What does the iframe `title` help communicate to assistive technology?
7. Why should a page include a direct link near an embedded video?
8. Explain why a fixed width can cause horizontal overflow on a phone.
9. What does `aspect-ratio: 16 / 9` do in the responsive wrapper example?
10. Add a start time of 30 seconds to an embed URL.
11. When an HTML `src` contains multiple query parameters, what separates them in the markup?
12. Why is `&amp;` used between query parameters in HTML source?
13. What does `loading="lazy"` ask the browser to do?
14. Is lazy loading an exact guarantee about when the iframe loads? Explain.
15. Why should autoplay generally be avoided for an ordinary video page?
16. What extra parameter is commonly paired with `loop=1` for looping one video?
17. What is one difference between a normal YouTube embed host and `youtube-nocookie.com`?
18. Does the privacy-enhanced host mean the browser makes no third-party connection? Explain.
19. List four possible reasons an otherwise valid iframe might show an error.
20. What text alternatives might help someone who cannot get the video's information from its visuals or audio?

## Coding challenges

### Challenge 1 - Lighthouse route introduction

Create a page section with a heading, a short introduction, and one YouTube iframe. Use a real embeddable video ID, a descriptive iframe title, fullscreen support, and a direct link to the video.

### Challenge 2 - Responsive film card

Make a video fit a narrow screen using a wrapper with a 16:9 aspect ratio. The iframe must fill the wrapper without creating horizontal scrolling. Add a heading and description.

### Challenge 3 - Start at the useful moment

Build an embed that starts near 75 seconds and keeps player controls visible. Add a one-sentence explanation of why playback starts there. Write query separators correctly in HTML.

### Challenge 4 - Respect a visitor's choice

Review a page that autoplays, hides controls, and repeats a video forever. Change its settings for a normal instructional video. Explain how a visitor can play, pause, seek, and open the video directly.

### Challenge 5 - Accessible mini film room

Create a complete page with two embedded videos. Give each iframe a unique, descriptive title, a nearby heading and summary, a direct watch link, responsive sizing, and lazy loading for the lower video. Use a privacy-enhanced embed host and explain in a page note that the player is an external service.

## Quick review

- Use an `<iframe>` to embed a YouTube player in a page.
- Build the iframe URL with `/embed/VIDEO_ID` and replace the placeholder ID.
- Give every iframe a descriptive `title` and keep a direct video link nearby.
- Use a responsive wrapper and `aspect-ratio` to fit the player to narrow screens.
- Add query parameters after `?` and separate them with `&amp;` in HTML source.
- `start`, `controls`, `mute`, `autoplay`, and `loop` request player behavior.
- `loading="lazy"` asks the browser to defer an off-screen iframe when appropriate.
- Privacy-enhanced embeds still connect to a third-party service.
- Check embed permissions, provide useful text alternatives, and test the published page.

| [Previous: Build a Field Recording Listening Room](087-build-a-field-recording-listening-room.md) | [Next: Build the Afterdark Observatory Media Guide](089-build-the-afterdark-observatory-media-guide.md) |
| --- | ---: |

## References

- [Responsive images and media](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_video_and_audio)
