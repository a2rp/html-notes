| [Previous: Build a Small-Screen Video Showcase](088-build-a-small-screen-video-showcase.md) | [Next: Make HTML Pages Easier for Everyone to Use](090-make-html-pages-easier-for-everyone-to-use.md) |
| --- | ---: |

# 089 - Build the Afterdark Observatory Media Guide

**Main idea:** Build a small media guide for an imaginary observatory. Combine a locally hosted video, an audio recording, and a YouTube embed. Give every media item context, controls, and a useful alternative.

**Prerequisites:** Chapters 001 to 088

## Project brief

The Afterdark Observatory welcomes visitors to a night-sky viewing session. Its media guide introduces a meteor shower, plays a short recording from the observatory dome, and embeds a public video about the night sky. Visitors should be able to choose which media to play and understand what each one contains.

This project brings together three kinds of media:

- A local video played with the HTML `<video>` element.
- A local sound recording played with the HTML `<audio>` element.
- A YouTube video placed in the page with an `<iframe>`.

The page uses only HTML and a small amount of CSS for a responsive video frame. The media paths and YouTube ID below are example placeholders. Put real files in the project and replace `VIDEO_ID` with a YouTube video that allows embedding.

## Plan the project files

Use clear file names and keep media together in an `assets` folder:

```text
afterdark-observatory/
    index.html
    assets/
        meteor-shower.mp4
        meteor-shower-poster.jpg
        observatory-night.ogg
        observatory-night.mp3
        sky-guide.vtt
```

The poster is a preview image for the locally hosted video. The `.vtt` file is an optional WebVTT caption track. The example page includes it, so add a real caption file with matching captions before expecting captions to appear.

Use recordings and videos that you created, licensed, or have permission to publish. If you do not have two audio formats, remove the source you do not have or create another supported format. A file path in HTML does not create or download a media file.

## Step 1 - Give the page a clear structure

Start with the standard document structure, page title, main heading, and a short introduction. Use a `section` for each media item so each part has a clear heading.

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Afterdark Observatory Media Guide</title>
</head>
<body>
    <header>
        <p>AFTERDARK OBSERVATORY</p>
        <h1>A closer look at the night sky</h1>
        <p>Watch, listen, and prepare for tonight's meteor watch.</p>
    </header>

    <main>
        <!-- Add the video, audio, and YouTube sections here. -->
    </main>

    <footer>
        <p>Afterdark Observatory - Visitor media guide</p>
    </footer>
</body>
</html>
```

The document language helps browsers and assistive technologies interpret text. The viewport setting helps the page use the screen width on mobile devices. The `header`, `main`, and `footer` elements give the page meaningful landmarks.

## Step 2 - Add a local video with controls

Use `<video>` for a video file stored in the project. Add `controls` so visitors decide when to play, pause, or seek. The `poster` image appears before a video frame is ready.

```html
<section aria-labelledby="meteor-film-title">
    <h2 id="meteor-film-title">A minute beneath the meteor shower</h2>
    <p>Watch the observatory team prepare the roof for a clear night.</p>

    <video controls poster="assets/meteor-shower-poster.jpg">
        <source src="assets/meteor-shower.mp4" type="video/mp4">
        <track
            src="assets/sky-guide.vtt"
            kind="captions"
            srclang="en"
            label="English captions">
        <p>
            This browser cannot play the video.
            <a href="assets/meteor-shower.mp4">Download the meteor shower video</a>.
        </p>
    </video>

    <p>
        The team opens the dome, checks the horizon, and points the telescope
        toward the northern sky.
    </p>
</section>
```

The `track` element connects a timed text file. Its caption cues must match the video. A poster is a visual preview, not a replacement for captions or a description of important visual information. Keep fallback content inside the video element and a visible description or transcript outside it when useful.

If the video is not accompanied by a real caption file, omit the `<track>` element until one exists. An empty or invented file path creates a broken caption request.

## Step 3 - Add the observatory sound recording

Use `<audio>` for sound that does not need a video picture. Provide controls and use multiple source formats only when those files actually exist.

```html
<section aria-labelledby="night-sounds-title">
    <h2 id="night-sounds-title">Sounds inside the dome</h2>
    <p>A quiet recording of the telescope motor and the night crew at work.</p>

    <audio controls preload="none">
        <source src="assets/observatory-night.ogg" type="audio/ogg">
        <source src="assets/observatory-night.mp3" type="audio/mpeg">
        <p>
            This browser cannot play the recording.
            <a href="assets/observatory-night.mp3">Download the observatory recording</a>.
        </p>
    </audio>

    <h3>Sound description</h3>
    <p>A motor turns slowly, followed by a short radio check and a soft dome hum.</p>
</section>
```

`preload="none"` asks the browser not to preload the recording. It is a hint, so the browser can make the final loading decision. A sound description tells visitors what a non-spoken recording contains. For speech, provide an accurate transcript instead.

## Step 4 - Embed a YouTube field briefing

Use an iframe when a video is hosted on YouTube. Replace the sample ID with a real video ID and choose a video that allows embedding.

```html
<section aria-labelledby="briefing-title">
    <h2 id="briefing-title">Before you look up</h2>
    <p>A short video briefing explains how to prepare for a meteor watch.</p>

    <div class="video-frame">
        <iframe
            src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
            title="Preparing for a meteor watch"
            loading="lazy"
            allow="encrypted-media; picture-in-picture; web-share"
            allowfullscreen>
        </iframe>
    </div>

    <p>
        <a href="https://www.youtube.com/watch?v=VIDEO_ID">
            Open the meteor watch briefing on YouTube
        </a>
    </p>
</section>
```

The `title` identifies the embedded player. The link gives visitors another way to open the video. `loading="lazy"` asks the browser to wait before loading this off-screen embed when appropriate. The privacy-enhanced host can reduce cookie use before interaction, but the iframe still connects to an external service.

## Step 5 - Make the YouTube player responsive

Give the iframe a container with a 16:9 ratio so it fits a narrow screen without horizontal overflow. Add these rules inside a `<style>` element in the document head or in a CSS file:

```css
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

video {
    display: block;
    width: 100%;
    max-width: 800px;
    height: auto;
}
```

The same video width rule lets the local video shrink to its container while preserving its proportions. `max-width` prevents either player from growing beyond 800 pixels.

## Step 6 - Assemble the complete page

This complete version combines the previous steps. Use it as a starting point, then replace placeholder paths and text with your own media. Add the CSS to the `<style>` element in the head.

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Afterdark Observatory Media Guide</title>
    <style>
        body {
            max-width: 960px;
            margin: 0 auto;
            padding: 24px;
            font-family: Arial, sans-serif;
            line-height: 1.6;
        }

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

        video {
            display: block;
            width: 100%;
            max-width: 800px;
            height: auto;
        }

        section {
            margin-block: 40px;
        }
    </style>
</head>
<body>
    <header>
        <p>AFTERDARK OBSERVATORY</p>
        <h1>A closer look at the night sky</h1>
        <p>Watch, listen, and prepare for tonight's meteor watch.</p>
    </header>

    <main>
        <section aria-labelledby="meteor-film-title">
            <h2 id="meteor-film-title">A minute beneath the meteor shower</h2>
            <p>Watch the observatory team prepare the roof for a clear night.</p>

            <video controls poster="assets/meteor-shower-poster.jpg">
                <source src="assets/meteor-shower.mp4" type="video/mp4">
                <track
                    src="assets/sky-guide.vtt"
                    kind="captions"
                    srclang="en"
                    label="English captions">
                <p>
                    This browser cannot play the video.
                    <a href="assets/meteor-shower.mp4">Download the video</a>.
                </p>
            </video>

            <p>
                The team opens the dome, checks the horizon, and points the
                telescope toward the northern sky.
            </p>
        </section>

        <section aria-labelledby="night-sounds-title">
            <h2 id="night-sounds-title">Sounds inside the dome</h2>
            <p>A quiet recording of the telescope motor and the night crew at work.</p>

            <audio controls preload="none">
                <source src="assets/observatory-night.ogg" type="audio/ogg">
                <source src="assets/observatory-night.mp3" type="audio/mpeg">
                <p>
                    This browser cannot play the recording.
                    <a href="assets/observatory-night.mp3">Download the recording</a>.
                </p>
            </audio>

            <h3>Sound description</h3>
            <p>A motor turns slowly, followed by a short radio check and a soft dome hum.</p>
        </section>

        <section aria-labelledby="briefing-title">
            <h2 id="briefing-title">Before you look up</h2>
            <p>A short video briefing explains how to prepare for a meteor watch.</p>

            <div class="video-frame">
                <iframe
                    src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
                    title="Preparing for a meteor watch"
                    loading="lazy"
                    allow="encrypted-media; picture-in-picture; web-share"
                    allowfullscreen>
                </iframe>
            </div>

            <p>
                <a href="https://www.youtube.com/watch?v=VIDEO_ID">
                    Open the briefing on YouTube
                </a>
            </p>
        </section>
    </main>

    <footer>
        <p>Afterdark Observatory - Visitor media guide</p>
    </footer>
</body>
</html>
```

The structure separates a local video, a local audio recording, and the YouTube embed. The page does not start any of them automatically. Each media item has a heading, context, and controls or a direct link.

## Step 7 - Make the media files real

Before testing, create the `assets` folder and put the media files in it. Match every filename and capitalization exactly. If your files are named differently, update the paths in the HTML.

For example, if your recording is named `dome-at-night.mp3`, change:

```html
<source src="assets/observatory-night.mp3" type="audio/mpeg">
```

to:

```html
<source src="assets/dome-at-night.mp3" type="audio/mpeg">
```

Do not list a second `<source>` unless that alternate file is present. Do not include a `<track>` until the matching WebVTT captions file exists and contains timed captions for this video.

## Step 8 - Review the finished guide

Check the page in a browser and confirm that:

1. The page title and main heading describe the observatory guide.
2. The local video loads, has controls, and displays its poster.
3. Captions appear when a valid WebVTT file is included and selected.
4. The audio recording plays and has a useful sound description or transcript.
5. The YouTube embed uses a real ID and permits embedding.
6. Each iframe has a unique descriptive title and a direct link.
7. The players fit a narrow screen without causing horizontal scrolling.
8. No media starts automatically.
9. Every file path works after the page is published.

## Exercises

1. What are the three media types combined in the Afterdark Observatory guide?
2. Which HTML element plays a local video file?
3. Which HTML element plays a local audio file?
4. Which HTML element embeds the YouTube player?
5. Why does the project use both `controls` and nearby descriptive text?
6. What does the `poster` attribute show before a local video plays?
7. What information do `kind`, `srclang`, and `label` provide on the `<track>` element?
8. Why should you not include a `<track>` if the WebVTT file does not exist?
9. What is the purpose of listing more than one `<source>` in an audio or video element?
10. What does `preload="none"` request for the observatory recording?
11. Why does the YouTube iframe need a real video ID?
12. What does the iframe `title` describe?
13. Why is there a direct YouTube link below the iframe?
14. What does `loading="lazy"` ask the browser to do?
15. How does the 16:9 wrapper help the YouTube player on a phone?
16. Why should a page avoid autoplaying its local audio or video?
17. What should you do when your media file has a different name than the sample path?
18. What is one privacy consideration when embedding a third-party video?
19. Name four checks you would make before publishing the guide.
20. Why should the page summarize important visual or spoken information from a media item?

## Coding challenges

### Challenge 1 - Build the observatory introduction

Write the document skeleton with a meaningful page title, language, viewport setting, header, main heading, introduction, and footer. Use the Afterdark Observatory theme or invent a different learning location.

### Challenge 2 - Add a captioned telescope clip

Add a local video with controls, a poster, a source with the correct type, and an English caption track. Include a short description of the video below it. Use paths to files you actually have or clearly mark the paths you still need to provide.

### Challenge 3 - Create an audio listening card

Add a sound recording with controls, two real format alternatives if available, a fallback download link, and a transcript or sound description. Do not autoplay it.

### Challenge 4 - Make the briefing responsive

Add a YouTube briefing inside a 16:9 responsive wrapper. Give the iframe a unique title, use lazy loading, include a direct link, and test the layout at a narrow width.

### Challenge 5 - Finish and audit the media guide

Assemble the full page with one local video, one local audio recording, and one YouTube embed. Check every media path and title, remove any unavailable source or track, verify that controls are available, and write down two improvements for visitors who cannot use audio or video.

## Quick review

- `<video>` plays local video, `<audio>` plays local sound, and `<iframe>` can embed YouTube.
- Use real media files and make every path match the project folder.
- Add controls and give each media section a heading and useful context.
- Use a valid WebVTT caption file when adding a video `<track>`.
- Use an iframe title and direct watch link for embedded video.
- Keep the YouTube frame responsive with a wrapper and `aspect-ratio`.
- Avoid autoplay and use lazy loading thoughtfully for external embeds.
- Provide captions, transcripts, sound descriptions, or summaries where they help visitors understand the media.
- Test all local files, captions, embeds, and narrow-screen layouts after publishing.

| [Previous: Build a Small-Screen Video Showcase](088-build-a-small-screen-video-showcase.md) | [Next: Make HTML Pages Easier for Everyone to Use](090-make-html-pages-easier-for-everyone-to-use.md) |
| --- | ---: |

## References

- [HTML media elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video)
