| [Previous: Create Scalable Graphics with SVG](083-create-scalable-graphics-with-svg.md) | [Next: Build a Guided Trail Video Page](085-build-a-guided-trail-video-page.md) |
| --- | ---: |

# 084 - Add Audio and Video to a Web Page

**Main idea:** HTML media elements let a browser play sound and video files in a page. Choose usable media files, give people playback controls, and provide alternatives for different formats and access needs.

**Prerequisites:** Chapters 001 to 083

## What web media includes

Web media can include recorded sound, music, spoken instructions, video, and animation. A media file contains encoded audio or video data. HTML can place a media player in a page so the browser can load and play a supported file.

The `<audio>` element is for sound. The `<video>` element is for moving pictures, with or without sound. Browsers include their own playback controls when you add the `controls` attribute. A visitor does not need a separate browser plugin for ordinary audio or video playback.

Choose the element based on the content. A spoken field guide fits `<audio>`. A short clip showing a trail fits `<video>`. A video and an audio recording are different forms of media, even if they describe the same walk.

## Understand file extensions and media types

A filename extension is a useful clue about a file, but it does not prove that every browser can play it. A media file may contain a container format and one or more encoded streams called codecs. Browser and device support can vary, so test the actual file in the browsers you intend to support.

| Kind of media | Common file extensions | Example media type |
| --- | --- | --- |
| Video in an MP4 container | `.mp4` | `video/mp4` |
| Video in a WebM container | `.webm` | `video/webm` |
| Compressed audio such as MP3 | `.mp3` | `audio/mpeg` |
| Audio in an Ogg container | `.ogg` | `audio/ogg` |
| Uncompressed waveform audio | `.wav` | `audio/wav` |

These names are examples, not a promise that every file using the extension is playable everywhere. The codecs inside the file matter. A server should also send an appropriate `Content-Type` header for each media file.

Use media you own or have permission to publish. Large files take longer to download and can use a visitor's data, so choose a reasonable file size and avoid loading media before it is needed.

## Add a video with browser controls

The `controls` attribute asks the browser to show playback controls. The width and height reserve a playback area in the page:

```html
<video controls width="640" height="360" poster="images/reedbank-trail.jpg">
    <source src="media/reedbank-trail.webm" type="video/webm">
    <source src="media/reedbank-trail.mp4" type="video/mp4">
    <p>
        This browser cannot play the embedded video.
        <a href="media/reedbank-trail.mp4">Download the trail video</a>.
    </p>
</video>
```

The browser can try the listed sources in order and choose one it can play. The `type` value tells it what kind of media a source claims to be. The `poster` image gives a preview frame before the video has a frame to show.

The paragraph inside `<video>` is fallback content for a browser that does not support the element. Keep an ordinary link to the file when downloading it is a useful alternative.

## Add a single video file

When you only have one source, you can place its path directly in `src`:

```html
<video src="media/pond-at-dawn.mp4" controls width="640" height="360">
    <p>
        Watch the <a href="media/pond-at-dawn.mp4">pond video file</a> in a media player.
    </p>
</video>
```

This version is shorter, but it has only one media source. If a visitor's browser cannot decode that file, there is no alternate source to try.

## Add audio with browser controls

Use `<audio>` for a recording that does not need a video display area:

```html
<figure>
    <figcaption>Listen to a dawn chorus from the reed beds.</figcaption>

    <audio controls>
        <source src="media/reed-bed-chorus.ogg" type="audio/ogg">
        <source src="media/reed-bed-chorus.mp3" type="audio/mpeg">
        <p>
            This browser cannot play the recording.
            <a href="media/reed-bed-chorus.mp3">Download the audio file</a>.
        </p>
    </audio>
</figure>
```

The `<figure>` groups the recording with its caption. The order of sources lets the browser check one candidate and then another if needed. Use a description that tells the visitor what they will hear.

## Offer more than one source

The `<source>` element gives a media element another file to try. It is an empty element, so it has no closing tag. Put the source candidates inside `<audio>` or `<video>` before any track elements or fallback content:

```html
<audio controls>
    <source src="media/walk-introduction.mp3" type="audio/mpeg">
    <source src="media/walk-introduction.ogg" type="audio/ogg">
    <p><a href="media/walk-introduction.mp3">Download the introduction</a>.</p>
</audio>
```

If only one source is supported by the browser, it can play that source. If none can be played, the fallback content is available. Multiple sources help with format support, but do not compensate for a missing file or a server that sends the wrong media type.

Use file paths that match your project structure. If your files are arranged like this:

```text
site/
    index.html
    media/
        bird-call.mp3
        trail-clip.mp4
    images/
        trail-poster.jpg
```

Then `media/bird-call.mp3` and `images/trail-poster.jpg` are relative paths from `index.html`. A path with a typo or different letter casing may work on one computer and fail after deployment.

## Choose media loading behavior carefully

The `preload` attribute is a hint about how much media data the browser should load before the visitor presses play:

```html
<audio controls preload="none">
    <source src="media/long-interview.mp3" type="audio/mpeg">
</audio>
```

- `preload="none"` asks the browser not to preload the media data.
- `preload="metadata"` asks for basic information such as duration when available.
- `preload="auto"` allows the browser to decide whether to load more data.

These are hints. The browser may choose a different loading behavior. For a large recording that starts below the fold, avoid asking every page visitor to download the entire file immediately.

Avoid starting sound unexpectedly. Autoplay can interrupt people, use data, and cause problems for visitors who rely on assistive technology. Give people control over when media plays. If a muted looping video is used as a decorative background, it should not replace meaningful information and should respect reduced-motion preferences.

## Add captions and transcripts

Captions provide text for spoken dialogue and important sounds. A video can include a WebVTT caption file through the `<track>` element:

```html
<video controls width="640" height="360">
    <source src="media/shoreline-walk.mp4" type="video/mp4">
    <track src="captions/shoreline-walk-en.vtt"
           kind="captions"
           srclang="en"
           label="English"
           default>
    <p><a href="media/shoreline-walk.mp4">Download the video</a>.</p>
</video>
```

The track file must exist and contain valid caption cues. The `srclang` value identifies its language, and `label` gives the visitor a readable track name. The `default` attribute selects it initially when available.

Provide a transcript near an audio recording when its spoken or musical content matters:

```html
<figure>
    <figcaption>Field guide: identifying three calls at sunrise</figcaption>
    <audio controls src="media/three-morning-calls.mp3">
        Your browser does not support this audio player.
    </audio>
</figure>

<details>
    <summary>Read the recording transcript</summary>
    <p>
        The first call is a short two-note whistle. A second bird answers
        from farther away, followed by a rapid series of chirps.
    </p>
</details>
```

Use captions for video and transcripts for audio when people need the spoken content in text. Fallback text inside a media element only handles unsupported playback; it is not a transcript.

## Keep video sizing proportional

The `width` and `height` attributes provide the intended display dimensions. If CSS resizes a video, keep its proportions:

```html
<video class="walk-video" controls width="640" height="360" poster="images/walk-poster.jpg">
    <source src="media/walk-through.webm" type="video/webm">
    <source src="media/walk-through.mp4" type="video/mp4">
</video>
```

```css
.walk-video {
    display: block;
    width: min(100%, 40rem);
    height: auto;
}
```

The CSS lets the video shrink to fit a narrow screen without stretching it wider or taller than its container. Keep a useful poster image, especially when the first frame is black or uninformative.

## Use embedded media from another service

Some hosted players provide an embed URL that can be placed in an `<iframe>`. Use the embed code provided by the service, give the frame a descriptive `title`, and set an appropriate loading behavior:

```html
<iframe
    src="https://video.example/embed/wetland-walk"
    title="Video: a guided walk through the wetland"
    width="640"
    height="360"
    loading="lazy"
    allowfullscreen>
</iframe>
```

This example uses a placeholder URL and will not load a real video. Replace it with a valid embed URL from a service you trust. An iframe loads another page, so check the provider's privacy, availability, and sharing settings. Use the service's official embed instructions rather than copying a normal watch-page URL into `src`.

## Put the pieces into a media page

Here is a compact page for a fictional nature guide. It introduces the media, provides controls and a poster, then offers a transcript link:

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Reedbank Morning Walk</title>
    </head>
    <body>
        <header>
            <p>Reedbank Field Guide</p>
        </header>

        <main>
            <h1>A morning beside the reed beds</h1>
            <p>Watch the path from the footbridge to the quiet pond.</p>

            <video controls width="640" height="360" poster="images/footbridge-poster.jpg">
                <source src="media/footbridge-walk.webm" type="video/webm">
                <source src="media/footbridge-walk.mp4" type="video/mp4">
                <p><a href="media/footbridge-walk.mp4">Download the walk video</a>.</p>
            </video>

            <h2>Listen to the morning calls</h2>
            <audio controls preload="metadata">
                <source src="media/morning-calls.ogg" type="audio/ogg">
                <source src="media/morning-calls.mp3" type="audio/mpeg">
                <p><a href="media/morning-calls.mp3">Download the audio recording</a>.</p>
            </audio>

            <p><a href="transcripts/morning-calls.html">Read the morning calls transcript</a>.</p>
        </main>

        <footer>
            <p>Pause playback when you are ready to continue exploring.</p>
        </footer>
    </body>
</html>
```

The file paths are examples and need matching files in the project. The page can display media controls, but playback still depends on the files being present, encoded in a supported way, and served correctly.

## Common mistakes

- Assuming a file extension alone guarantees that its audio or video codec will play.
- Leaving out `controls`, making it difficult for a visitor to start or pause playback.
- Linking to a missing or incorrectly cased media path.
- Providing several source files but giving them incorrect `type` values.
- Starting sound automatically without the visitor's choice.
- Stretching a video to dimensions that do not match its proportions.
- Relying on fallback text as a substitute for captions or a transcript.
- Providing a caption track path that does not point to a real WebVTT file.
- Embedding a normal video page URL when the provider requires a separate embed URL.
- Assuming a form or media embed works without checking the files and server response after deployment.

## Exercises

1. Explain what the `<audio>` and `<video>` elements are used for.
2. Name two differences between a file extension and a codec.
3. Write a video element with controls, a poster image, and a fallback download link.
4. Add two video sources with matching `type` values.
5. Write an audio player that uses two source formats and has controls.
6. Explain why listing multiple sources can help a browser play media.
7. What role does the `type` attribute on `<source>` play?
8. Add a caption track in English to a video.
9. Explain why fallback text does not replace video captions.
10. Add a transcript link below an audio player.
11. Choose a `preload` value for a long recording that should not load until requested. Explain your choice.
12. Explain why autoplaying sound can make a page difficult to use.
13. Fix a video element whose width and height make the picture look stretched.
14. Given a folder with `index.html` and a `media` subfolder, write a relative path to `media/call.mp3`.
15. Explain why a correct file extension does not guarantee playback in every browser.
16. Write an iframe for an embedded media player with a useful `title` and lazy loading.
17. List three things to check when a media player appears but will not play its file.
18. Explain why a server should send an appropriate media `Content-Type` header.

## Coding challenges

### Challenge 1 - Two-format field recording

Create an audio player for a field recording. Provide two source formats, browser controls, a meaningful caption, and a transcript section. Add a download link as an alternative.

### Challenge 2 - Trail video with captions

Create a responsive video player with a poster image, two source formats, a caption track, and fallback download text. Keep the video proportions on narrow screens.

### Challenge 3 - Media file map

Design a small project folder for a nature audio and video page. Write the HTML paths for every media and poster file, then check that every path matches the folder names exactly.

### Challenge 4 - Hosted recording embed

Add an iframe for a fictional hosted recording. Include a descriptive title, lazy loading, and a short note that explains which provider URL must be replaced before the page can work.

### Challenge 5 - Accessible media feature

Build a page with one audio recording and one video. Include controls, captions for speech in the video, and a transcript for the audio. Add clear headings and explain the media content before each player.

## Quick review

- Use `<audio>` for sound and `<video>` for moving pictures.
- Add `controls` so visitors can operate playback.
- Use `<source>` to list candidate files and their media types.
- A file extension is not a guarantee of codec or browser support.
- Provide captions for video speech and meaningful sounds, and transcripts for important audio.
- Use `preload` thoughtfully and avoid unexpected autoplay.
- Check media paths, file encoding, and server media types when playback fails.
- A hosted player in an iframe needs a valid embed URL and a descriptive title.

| [Previous: Create Scalable Graphics with SVG](083-create-scalable-graphics-with-svg.md) | [Next: Build a Guided Trail Video Page](085-build-a-guided-trail-video-page.md) |
| --- | ---: |

## References

- [Audio and video elements](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_video_and_audio)
