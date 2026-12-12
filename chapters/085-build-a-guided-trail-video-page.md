| [Previous: Add Audio and Video to a Web Page](084-add-audio-and-video-to-a-web-page.md) | [Next: Write Captions That Follow a Video](086-write-captions-that-follow-a-video.md) |
| --- | ---: |

# 085 - Build a Guided Trail Video Page

**Main idea:** Use the HTML `<video>` element to place a video in a page. Add sources, playback controls, a poster, captions, and sizing that works on different screens.

**Prerequisites:** Chapters 001 to 084

## Start with a video element

The `<video>` element creates a playback area. Add `controls` so visitors can play, pause, seek, and adjust the volume using the browser's player:

```html
<video controls width="640" height="360">
    <source src="media/mosslight-canopy-walk.mp4" type="video/mp4">
    <p>
        This browser cannot play the video.
        <a href="media/mosslight-canopy-walk.mp4">Download the trail video</a>.
    </p>
</video>
```

The `width` and `height` give the player an intended shape. The `<source>` element points to a media file and identifies its media type. The paragraph is fallback content for browsers that cannot use the video element.

The path is an example. The file must exist at that location and must contain video data in a format the visitor's browser can decode. A `.mp4` extension by itself does not guarantee support for every codec inside the file.

## Add more than one video source

Different files can contain equivalent video in different formats. Put multiple `<source>` elements inside the video element so the browser can try each candidate:

```html
<video controls width="640" height="360">
    <source src="media/canopy-walk.webm" type="video/webm">
    <source src="media/canopy-walk.mp4" type="video/mp4">
    <p>
        Watch the <a href="media/canopy-walk.mp4">Mosslight Canopy Walk video</a>
        in a media player.
    </p>
</video>
```

The browser checks the listed sources and uses one it can play. Keep the `type` value consistent with the actual file. Multiple sources help with format support, but each file still needs to be present and served correctly.

If you use only one source, it is also valid to put `src` directly on `<video>`:

```html
<video src="media/canopy-walk.mp4" controls width="640" height="360">
    <a href="media/canopy-walk.mp4">Download the video</a>.
</video>
```

Use child `<source>` elements when you want to offer alternatives. Avoid nesting another `<video>` or `<audio>` inside a video element.

## Show a poster before playback

The `poster` attribute points to an image that represents the video before a video frame is available:

```html
<video
    controls
    width="640"
    height="360"
    poster="images/canopy-walk-poster.jpg">
    <source src="media/canopy-walk.mp4" type="video/mp4">
    <p><a href="media/canopy-walk.mp4">Download the canopy walk video</a>.</p>
</video>
```

Choose a poster that previews the clip clearly. The poster is not the video itself and does not provide captions or a description of the video's information.

## Give visitors playback choices

The browser supplies controls when `controls` is present. It is a boolean attribute: its presence turns the feature on. Writing `controls="false"` still means the attribute is present, so it does not turn controls off.

The following attributes affect playback:

- `muted` starts the media with its sound muted.
- `loop` starts the video again after it reaches the end.
- `autoplay` asks the browser to start playback automatically, but browser policies may prevent this.
- `playsinline` hints that playback can stay inside the page instead of taking over the full screen.

For a decorative silent loop, combine muted playback, inline playback, and loop only when it helps the page:

```html
<video autoplay muted loop playsinline width="640" height="360" aria-hidden="true">
    <source src="media/quiet-leaves-loop.mp4" type="video/mp4">
</video>
```

This video is marked decorative, so it should not carry information that is missing from the page's text. Autoplay behavior varies, especially for sound-on video. Do not use autoplay with audible content. For most instructional or story videos, let the visitor start playback with controls.

## Choose a loading hint

`preload` hints how much media data the browser should load before the visitor plays the video:

```html
<video controls preload="metadata" poster="images/canopy-poster.jpg" width="640" height="360">
    <source src="media/canopy-walk.mp4" type="video/mp4">
</video>
```

- `preload="none"` asks the browser not to preload the video data.
- `preload="metadata"` asks for basic information such as duration when available.
- `preload="auto"` leaves the browser free to load more data it expects will be useful.

These are hints. The browser can make a different choice based on its policies, device, or network. Do not combine `autoplay` with `preload` as though the preload setting can prevent autoplay: autoplay takes priority for loading behavior. For a long video that is not immediately needed, `preload="metadata"` or `preload="none"` can reduce unnecessary downloads.

## Add captions with a text track

Captions show spoken dialogue and important sounds as text. Use a `<track>` element to connect a WebVTT caption file to a video:

```html
<video controls width="640" height="360" poster="images/canopy-poster.jpg">
    <source src="media/canopy-walk.mp4" type="video/mp4">
    <track
        src="captions/canopy-walk-en.vtt"
        kind="captions"
        srclang="en"
        label="English"
        default>
    <p><a href="media/canopy-walk.mp4">Download the video</a>.</p>
</video>
```

The `src` points to the caption file. `kind="captions"` identifies the text track, `srclang` identifies its language, and `label` gives the visitor a readable name for it. `default` selects this track initially when it is available.

A small WebVTT file looks like this:

```text
WEBVTT

00:00:00.000 --> 00:00:03.000
Welcome to the Mosslight Canopy Walk.

00:00:03.000 --> 00:00:06.000
[Leaves rustling in a light breeze]
```

Save the cues as a `.vtt` file at the path used by `src`. Each cue has a start time, an end time, and the text to display. Captions should be checked against the actual video and include meaningful sounds, not just dialogue.

Subtitles usually translate dialogue for viewers who can hear the sound. Captions include dialogue and other important audio information. Use `kind="subtitles"` for translated dialogue and set `srclang` to that subtitle language.

## Provide a transcript or audio description

Captions do not always explain important visual action. Provide a nearby transcript or audio description when people need that information:

```html
<video controls width="640" height="360">
    <source src="media/canopy-walk.mp4" type="video/mp4">
    <track
        src="captions/canopy-walk-en.vtt"
        kind="captions"
        srclang="en"
        label="English captions"
        default>
    <p><a href="media/canopy-walk.mp4">Download the video</a>.</p>
</video>

<p>
    Transcript: The guide follows a raised wooden path through a grove,
    stops beside a small stream, and points out a nest high in an alder tree.
</p>
```

The transcript makes important spoken and visual details available as ordinary text. For a long recording, it can be a separate linked document. Fallback text inside `<video>` is not a substitute for captions or a transcript.

## Keep the video responsive

Give the video a useful aspect ratio with its dimensions, then allow CSS to shrink it to fit a smaller screen:

```html
<video class="trail-film" controls width="960" height="540" poster="images/trail-film-poster.jpg">
    <source src="media/trail-film.webm" type="video/webm">
    <source src="media/trail-film.mp4" type="video/mp4">
    <p><a href="media/trail-film.mp4">Download the trail film</a>.</p>
</video>
```

```css
.trail-film {
    display: block;
    width: min(100%, 60rem);
    height: auto;
}
```

The width can become smaller than 960 pixels while the height follows the same proportions. Avoid forcing a different width and height ratio, which can stretch the picture.

## Inspect a complete video page

This example brings a short introduction, a video, captions, and a transcript together:

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Mosslight Canopy Walk</title>
    </head>
    <body>
        <header>
            <p>Mosslight Nature Notes</p>
        </header>

        <main>
            <h1>Follow the canopy path</h1>
            <p>
                Take a three-minute walk through a quiet grove and along the
                stream below the old alder trees.
            </p>

            <video controls preload="metadata" width="960" height="540" poster="images/canopy-poster.jpg">
                <source src="media/canopy-walk.webm" type="video/webm">
                <source src="media/canopy-walk.mp4" type="video/mp4">
                <track
                    src="captions/canopy-walk-en.vtt"
                    kind="captions"
                    srclang="en"
                    label="English captions"
                    default>
                <p>
                    This browser cannot play the video.
                    <a href="media/canopy-walk.mp4">Download the canopy walk</a>.
                </p>
            </video>

            <section aria-labelledby="transcript-title">
                <h2 id="transcript-title">Video transcript</h2>
                <p>
                    The guide enters the grove, follows the raised path beside
                    the stream, and pauses to show an alder leaf.
                </p>
            </section>
        </main>

        <footer>
            <p>Take your time and leave the plants where they grow.</p>
        </footer>
    </body>
</html>
```

The local paths are examples and need matching files. The page is not complete until the video, poster, and caption track are available. Check each file after deployment, not only on a development computer.

## Common mistakes

- Leaving out `controls` and giving visitors no obvious way to start or pause the video.
- Assuming the file extension guarantees that the browser can decode the video's codec.
- Pointing `poster`, `source`, or `track` at a missing file.
- Writing `controls="false"` and expecting it to hide the controls.
- Using autoplay for a video with sound.
- Treating fallback text as a caption track.
- Adding a caption track with the wrong language or a file that does not contain valid WebVTT cues.
- Stretching the picture by forcing width and height to different proportions.
- Repeating the same media path in several sources without actually providing alternative formats.
- Making the video carry information that is not available through captions, a transcript, or nearby page text.

## Exercises

1. Write a video element with a width of 720, a height of 405, and browser controls.
2. Add two source files with correct type values and a fallback download link.
3. Explain the difference between the `poster` image and the first video frame.
4. Explain why `controls="false"` still enables controls.
5. Choose a `preload` value for a video that a visitor may not play. Explain why.
6. Write a muted, looping, inline video element for a decorative silent background.
7. Explain why autoplaying a video with sound can interrupt visitors.
8. Add a WebVTT captions track in English to a video.
9. Write two valid caption cues with timestamps and text.
10. Explain the difference between captions and translated subtitles.
11. Name two visual details that a transcript might describe when they are important to understanding a video.
12. Fix a video whose width is 800 and height is 200 when its real shape is 16:9.
13. Explain why the browser may not play a video even when its filename ends with `.mp4`.
14. List three paths that should be checked when a video example uses a source, poster, and track.
15. Describe how `preload="none"` differs from `preload="metadata"`.
16. Explain why fallback text is not a replacement for a download link, captions, or transcript.
17. Add a section heading and transcript below a video player.
18. Explain what should be tested after publishing a page that uses local media files.

## Coding challenges

### Challenge 1 - Canopy walk player

Create a video player for the Mosslight Canopy Walk. Add two source formats, a poster image, visible controls, and a download link. Write a short introduction above the player.

### Challenge 2 - Captioned nature clip

Add an English WebVTT caption file to a video. Include at least three cues, one of which describes an important sound. Make sure the track path, language, label, and cue timings match the video.

### Challenge 3 - Responsive field film

Build a video section that shrinks to fit a narrow page. Keep the picture's proportions, choose a clear poster, and add a transcript below the player.

### Challenge 4 - Playback behavior comparison

Create one ordinary video that visitors start with controls and one muted decorative loop. Explain why their playback settings differ and make sure the loop does not carry essential information.

### Challenge 5 - Check the media package

Plan a project folder containing an HTML page, two video source files, a poster, and a WebVTT caption file. Write each path in the markup, then check every path and type value against the folder contents.

## Quick review

- `<video>` creates a video player in the page.
- `controls` provides the browser's playback controls.
- `<source>` offers media files for the browser to try; `type` identifies each candidate.
- `poster` displays a preview image before a video frame is available.
- `preload`, `autoplay`, `muted`, `loop`, and `playsinline` affect loading or playback behavior.
- Use `<track kind="captions">` with a valid WebVTT file for captions.
- Provide a transcript or audio description when visual information matters.
- Keep video proportions when resizing and check local media paths after deployment.

| [Previous: Add Audio and Video to a Web Page](084-add-audio-and-video-to-a-web-page.md) | [Next: Write Captions That Follow a Video](086-write-captions-that-follow-a-video.md) |
| --- | ---: |

## References

- [Video element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video)
