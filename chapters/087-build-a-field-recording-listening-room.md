| [Previous: Write Captions That Follow a Video](086-write-captions-that-follow-a-video.md) | [Next: Build a Small-Screen Video Showcase](088-build-a-small-screen-video-showcase.md) |
| --- | ---: |

# 087 - Build a Field Recording Listening Room

**Main idea:** Use the HTML `<audio>` element to put sound recordings on a web page. Give visitors playback controls, offer compatible files, and provide the words or context they need to understand each recording.

**Prerequisites:** Chapters 001 to 086

## A listening room for field recordings

In this chapter, we will make a small listening room for imaginary field recordings from the Greywater Coast. Visitors can play a rain recording, a harbor bell, or a short spoken note. The HTML stays useful even before any visual styling is added.

The `<audio>` element embeds sound playback in a page. Add the `controls` attribute to show the browser's built-in player. A visitor can then start, pause, seek, and adjust the volume using controls provided by their browser.

```html
<audio controls>
    <source src="media/harbor-bell.mp3" type="audio/mpeg">
    <p>Your browser does not support embedded audio.</p>
</audio>
```

The audio file must exist at the path in `src`, and it must contain audio in a format the browser can decode. The filename and the HTML alone do not create the recording.

## What the audio element does

`<audio>` provides a player for sound. It does not display a video frame or a visible image for the recording. Its playback controls are drawn by the browser and can look different across browsers and devices.

The element can use one file directly with `src`, or it can contain one or more `<source>` elements. Use `controls` for ordinary recordings so visitors decide when to listen.

```html
<audio src="media/tide-pools.mp3" controls>
    <a href="media/tide-pools.mp3">Download the tide-pool recording</a>
</audio>
```

This shorter form is useful when you have one media file. The fallback link gives visitors another way to access that file if their browser cannot use the audio element.

## Offer more than one format

Browsers do not all support the same audio formats and codecs. Put alternate files in `<source>` elements so the browser can choose a source it can play:

```html
<audio controls>
    <source src="media/greywater-rain.ogg" type="audio/ogg">
    <source src="media/greywater-rain.mp3" type="audio/mpeg">
    <p>
        This browser cannot play the recording.
        <a href="media/greywater-rain.mp3">Download the rain recording</a>.
    </p>
</audio>
```

The browser examines the sources in order and can use a supported one. Put the preferred source first. The `type` value describes the media type and can help the browser decide whether to try a source.

Common examples include:

| File extension | Example media type | Typical use |
| --- | --- | --- |
| `.mp3` | `audio/mpeg` | Compressed audio with broad practical support |
| `.ogg` | `audio/ogg` | Audio in an Ogg container |
| `.wav` | `audio/wav` | Often uncompressed audio with larger files |

An extension is only a clue. A file can contain different codecs, and support varies. Check the actual recording in the browsers and devices you plan to support. The web server should also send a suitable `Content-Type` for media files.

If you offer only one file, a direct `src` is enough. If you offer alternatives, use child `<source>` elements. Do not put another `<audio>` element inside an audio element.

## `controls` is a boolean attribute

`controls` is a boolean attribute. Its presence turns the controls on, even if its value looks like false:

```html
<!-- Controls are shown. -->
<audio controls src="media/shore-wind.mp3"></audio>

<!-- Controls are still shown because the attribute is present. -->
<audio controls="false" src="media/shore-wind.mp3"></audio>
```

To omit the controls, omit the attribute. For a beginner page, leaving controls off is usually a poor choice because visitors may not know how to start or stop the audio.

## Add a title and transcript

The player tells visitors how to operate the recording, but it does not explain what the recording contains. Use a heading or caption to identify it. For speech, provide a transcript in nearby page content. A transcript also helps someone who cannot or does not want to listen.

```html
<section aria-labelledby="bell-title">
    <h2 id="bell-title">The last harbor bell</h2>
    <p>A short recording made at the Greywater Coast at dusk.</p>

    <audio controls>
        <source src="media/last-harbor-bell.mp3" type="audio/mpeg">
        <p>
            Audio playback is unavailable.
            <a href="media/last-harbor-bell.mp3">Download the harbor bell recording</a>.
        </p>
    </audio>

    <h3>Recording notes</h3>
    <p>A bell rings three times. Waves and distant gulls can be heard between the rings.</p>
</section>
```

For spoken audio, call the text a transcript and reproduce the spoken words accurately. For a soundscape without speech, a short description can identify meaningful sounds and context. Do not describe a short summary as a verbatim transcript.

## Build a page with several recordings

Use a separate heading and player for each recording. Clear labels help visitors choose before pressing Play.

```html
<main>
    <h1>Greywater Coast Sound Journal</h1>
    <p>Listen to short recordings from the coast.</p>

    <section aria-labelledby="rain-title">
        <h2 id="rain-title">Rain on the signal hut</h2>
        <p>Recorded during a spring storm near the old signal hut.</p>
        <audio controls preload="none">
            <source src="media/signal-hut-rain.ogg" type="audio/ogg">
            <source src="media/signal-hut-rain.mp3" type="audio/mpeg">
            <p>
                Audio playback is unavailable.
                <a href="media/signal-hut-rain.mp3">Download the rain recording</a>.
            </p>
        </audio>
    </section>

    <section aria-labelledby="bell-title">
        <h2 id="bell-title">The harbor bell</h2>
        <p>Three slow bell rings with waves in the background.</p>
        <audio controls preload="none">
            <source src="media/harbor-bell.mp3" type="audio/mpeg">
            <p>
                Audio playback is unavailable.
                <a href="media/harbor-bell.mp3">Download the harbor bell recording</a>.
            </p>
        </audio>
    </section>
</main>
```

The `aria-labelledby` attribute connects a section with its heading. The heading is still visible and useful to everyone. Each player has its own controls and recording description.

## Decide how media may load

The `preload` attribute gives the browser a hint about loading media before someone plays it. It is not a guarantee that exactly that amount will be downloaded.

```html
<audio controls preload="none" src="media/long-coast-interview.mp3"></audio>
<audio controls preload="metadata" src="media/short-bell.mp3"></audio>
<audio controls preload="auto" src="media/field-notes.mp3"></audio>
```

- `none` asks the browser not to preload the audio.
- `metadata` asks for information such as duration when available.
- `auto` allows the browser to load more of the file if it chooses.

Browsers can make their own decisions based on the device, connection, and page. For several or long recordings, `preload="none"` can avoid loading audio before a visitor chooses to listen. The visitor can still press Play to request it.

## Understand playback attributes

`loop` requests that playback restart after the recording ends. Use it only when repeating the sound is helpful.

```html
<audio controls loop src="media/soft-tide-loop.mp3"></audio>
```

`muted` starts the media with its audio output muted. Visitors can change the volume with the player controls.

```html
<audio controls muted src="media/shore-ambience.mp3"></audio>
```

`autoplay` requests playback as soon as the browser can start the media. Browsers may block autoplay, and unexpected sound can be disruptive. Do not autoplay audio with sound. Let visitors choose when to listen.

```html
<!-- Avoid this for an ordinary recording. -->
<audio controls autoplay src="media/harbor-bell.mp3"></audio>
```

Autoplay combined with `muted` is sometimes used for decorative media, but this chapter's recordings contain information, so a visitor-initiated player is the right choice.

## Keep media paths organized

An audio path is resolved from the page URL. If the project is arranged like this:

```text
sound-journal/
    index.html
    media/
        harbor-bell.mp3
        greywater-rain.ogg
```

then `media/harbor-bell.mp3` points from `index.html` to the file in the `media` folder.

```html
<audio controls src="media/harbor-bell.mp3"></audio>
```

Check spelling, capitalization, folders, and file extensions. A path that works on one computer can fail on a case-sensitive web server if the capitalization differs. Test the published page as well as the local copy.

## A complete listening-room page

This page combines headings, descriptions, two audio formats, controls, a transcript, and a download link. Replace the example paths with real recordings before expecting playback.

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Greywater Coast Sound Journal</title>
</head>
<body>
    <main>
        <h1>Greywater Coast Sound Journal</h1>
        <p>Small recordings from one stretch of coastline.</p>

        <section aria-labelledby="morning-title">
            <h2 id="morning-title">Morning tide</h2>
            <p>Waves move across the stones as seabirds call in the distance.</p>
            <audio controls preload="none">
                <source src="media/morning-tide.ogg" type="audio/ogg">
                <source src="media/morning-tide.mp3" type="audio/mpeg">
                <p>
                    This browser cannot play the recording.
                    <a href="media/morning-tide.mp3">Download the morning tide recording</a>.
                </p>
            </audio>
            <p>
                <a href="media/morning-tide.mp3">Download the audio file</a>
            </p>
            <h3>Sound description</h3>
            <p>Gentle surf, small stones shifting, and several distant seabird calls.</p>
        </section>

        <section aria-labelledby="spoken-note-title">
            <h2 id="spoken-note-title">Field note: the north pier</h2>
            <p>A spoken observation recorded beside the north pier.</p>
            <audio controls preload="none">
                <source src="media/north-pier-note.mp3" type="audio/mpeg">
                <p>
                    This browser cannot play the recording.
                    <a href="media/north-pier-note.mp3">Download the spoken note</a>.
                </p>
            </audio>
            <h3>Transcript</h3>
            <p>
                The water is higher than it was at sunrise. A rope taps against
                the pier whenever the wind comes in from the west.
            </p>
        </section>
    </main>
</body>
</html>
```

The fallback paragraph inside `<audio>` is for a browser that cannot use the element. It does not automatically appear as a transcript while the recording plays. The separate transcript or sound description remains ordinary page content.

## Common mistakes to avoid

- Leaving off `controls` and giving visitors no obvious way to start playback.
- Using a made-up file path or forgetting to add the recording to the project.
- Assuming an `.mp3`, `.ogg`, or `.wav` extension guarantees that the browser can decode the file.
- Writing an incorrect `type` value for a source.
- Adding `controls="false"` and expecting the controls to disappear.
- Treating fallback text as a transcript.
- Autoplaying sound when the visitor has not asked to hear it.
- Preloading many large recordings before visitors choose them.
- Giving several players vague labels such as "Audio 1" and "Audio 2".
- Forgetting to check media URLs and server responses after publishing.

## Exercises

1. Which HTML element embeds a sound recording in a page?
2. What does the `controls` attribute add to an audio player?
3. Is `controls="false"` the same as omitting `controls`? Explain.
4. Write an audio element that plays `media/market-bells.mp3` and shows controls.
5. Add a fallback download link to your answer for exercise 4.
6. Write two `<source>` elements for `rain.ogg` and `rain.mp3` with suitable media types.
7. What is the difference between putting `src` on `<audio>` and using child `<source>` elements?
8. Name the example media types for MP3, Ogg, and WAV files.
9. Why does an `.mp3` extension not guarantee that every browser can play a file?
10. What does `preload="none"` ask the browser to do?
11. How does `preload="metadata"` differ from `preload="auto"`?
12. Are preload values strict guarantees about exactly what will download? Explain.
13. What does the `loop` attribute request?
14. What does `muted` do when it is present?
15. Why should a page avoid autoplaying an informative recording with sound?
16. Explain why fallback content and a transcript serve different purposes.
17. Write a heading, description, and audio player for a recording called `train-platform.mp3`.
18. Add a transcript below a spoken recording. Keep the transcript visible as normal page text.
19. In a project with `index.html` and a sibling `media` folder, write the relative path to `media/forest-at-dawn.wav`.
20. List four things to check when an audio player appears but will not play its recording.

## Coding challenges

### Challenge 1 - Three sounds from the coast

Create a page with three recordings: a tide pool, a harbor bell, and a rainstorm. Give every player controls, a clear heading, and a one-sentence description. Use `preload="none"` for each recording.

### Challenge 2 - Offer alternate formats

Add two available formats for one recording. Put the preferred source first, provide the correct `type` values, and add a download link in the fallback content.

### Challenge 3 - Publish a spoken field note

Create a section for a spoken observation. Include an audio player, a transcript heading, and a complete transcript below the player. Make the recording understandable to someone who cannot listen to it.

### Challenge 4 - Find the broken player

Start with a player that has a misspelled filename, a mismatched media type, no controls, and autoplay. Correct each issue. Explain how you would confirm that the actual file and its published URL work.

### Challenge 5 - Plan a small audio library

Design a folder and page for five recordings. Give each recording a meaningful file name, a page heading, a short description, and an accessible transcript or sound description where useful. Decide which files should use alternate formats and which preload hint fits the page.

## Quick review

- `<audio>` embeds a sound player in a page.
- Add `controls` so visitors can play, pause, seek, and adjust volume.
- Use `src` for one file or child `<source>` elements for alternatives.
- Common example media types include `audio/mpeg`, `audio/ogg`, and `audio/wav`.
- Extensions and media types do not guarantee that a file's codecs are supported.
- `preload` is a hint, and the browser can decide how much to load.
- `loop`, `muted`, and `autoplay` affect playback behavior. Avoid surprising visitors with audible autoplay.
- Fallback content is not a transcript. Put transcripts and sound descriptions in the page.
- Use descriptive labels, working relative paths, and test the published media files.

| [Previous: Write Captions That Follow a Video](086-write-captions-that-follow-a-video.md) | [Next: Build a Small-Screen Video Showcase](088-build-a-small-screen-video-showcase.md) |
| --- | ---: |

## References

- [Audio element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/audio)
