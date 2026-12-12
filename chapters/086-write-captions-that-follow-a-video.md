| [Previous: Build a Guided Trail Video Page](085-build-a-guided-trail-video-page.md) | [Next: Build a Field Recording Listening Room](087-build-a-field-recording-listening-room.md) |
| --- | ---: |

# 086 - Write Captions That Follow a Video

**Main idea:** A WebVTT text track can show timed captions or subtitles while a video plays. Write clear cues, connect the file with `<track>`, and check timing and meaning against the actual video.

**Prerequisites:** Chapters 001 to 085

## Captions are timed text

Captions are text that appears in sync with a video. They can include spoken words, speaker changes, and sounds that matter to understanding the scene. A subtitle track usually translates spoken dialogue into another language. Both can be provided as timed text tracks.

Captions help people who cannot hear the audio, people who watch with the sound off, and people who want to follow dialogue in a noisy environment. Captions should describe the audio that matters. A transcript is useful too, but a transcript alone does not keep each line synchronized with the video.

WebVTT is a plain-text format for timed text. A caption file commonly ends in `.vtt` and begins with the required `WEBVTT` header.

## Write your first WebVTT file

Create a file named `canopy-walk-en.vtt`:

```text
WEBVTT

00:00:00.000 --> 00:00:03.000
Welcome to the Mosslight Canopy Walk.

00:00:03.000 --> 00:00:06.000
We are following the raised path above the stream.
```

The file starts with `WEBVTT`. Each cue has a start time, an arrow, an end time, and one or more lines of text. A blank line separates one cue from the next.

The timestamp format used here is `hours:minutes:seconds.milliseconds`. For example, `00:00:03.250` is 3.25 seconds into the video. Use a period before milliseconds and the exact arrow `-->` between times.

## Add the track to a video

Put `<track>` inside `<video>`, after any `<source>` elements and before fallback content:

```html
<video controls width="720" height="405" poster="images/canopy-poster.jpg">
    <source src="media/canopy-walk.mp4" type="video/mp4">
    <track
        src="captions/canopy-walk-en.vtt"
        kind="captions"
        srclang="en"
        label="English captions"
        default>
    <p><a href="media/canopy-walk.mp4">Download the canopy walk video</a>.</p>
</video>
```

The `src` value points to the WebVTT file. `kind` identifies the type of text track. `srclang` gives its language, and `label` is a name people can choose in the player. The boolean `default` attribute marks this track as the default choice when the browser selects an initial track.

The track path must match the real folder and file names. Keep the file encoded as UTF-8 and test the player with the caption file available from the same deployed project.

## Read the timing line

A cue starts at its first timestamp and ends at its second timestamp:

```text
00:00:08.000 --> 00:00:11.400
The footbridge crosses the narrowest part of the stream.
```

The cue appears from 8 seconds until 11.4 seconds. Its end time must be later than its start time. Set the times to match the speech or sound in the video, not an estimate based on how long the sentence looks on screen.

You can use a shorter timestamp when the video is less than an hour long:

```text
01:12.500 --> 01:15.000
Look for the small fern beside the trail.
```

This cue begins at one minute and 12.5 seconds. Keep one timestamp style throughout a file so it is easy to read and check.

## Put multiple lines in a cue

A cue may have more than one text line. Keep the meaning together and break lines where a viewer can read them comfortably:

```text
00:00:15.000 --> 00:00:19.000
The young alder leaves are lighter
than the older leaves behind them.
```

Use punctuation to reflect the speaker's words. Do not place a complete paragraph in one cue if it remains on screen too long. Divide longer speech into shorter cues that follow the video's timing.

## Identify speakers and important sounds

Captions can identify a speaker when it is not clear who is speaking. WebVTT voice tags use `<v Speaker name>` before the words:

```text
00:00:20.000 --> 00:00:23.000
<v Guide>We will pause here and listen for a moment.

00:00:23.200 --> 00:00:25.000
<v Visitor>Was that call from the alder tree?
```

Include sound information in square brackets when it helps someone understand the scene:

```text
00:00:25.200 --> 00:00:28.000
[A woodpecker taps three times]

00:00:28.200 --> 00:00:30.000
[Water runs under the footbridge]
```

Do not caption every tiny background sound. Include sounds that change the meaning or help a viewer follow what happens, such as a knock before a character enters or an alarm that cannot be seen.

## Choose the right track kind

The `kind` attribute describes the purpose of a track:

- `captions` includes dialogue and important non-speech sounds, usually in the same language as the audio.
- `subtitles` usually provides translated dialogue for someone who can hear the audio.
- `descriptions` provides text descriptions of visual information. Player support can vary, so also provide an accessible alternative when it matters.
- `chapters` provides titles for sections of a video that help with navigation.
- `metadata` carries timed information for scripts or other uses and is not normally shown as captions.

Example English and Spanish text tracks:

```html
<video controls>
    <source src="media/canopy-walk.mp4" type="video/mp4">
    <track
        src="captions/canopy-walk-en.vtt"
        kind="captions"
        srclang="en"
        label="English captions"
        default>
    <track
        src="subtitles/canopy-walk-es.vtt"
        kind="subtitles"
        srclang="es"
        label="Español">
</video>
```

The first file captions the original audio in English. The second file provides Spanish subtitles. The language code and the text in each file should agree.

## Add cue identifiers

A cue can have an identifier on a line before its timestamps. Identifiers can make a long file easier to organize:

```text
bridge-introduction
00:00:00.000 --> 00:00:03.000
Welcome to the Mosslight Canopy Walk.

stream-pause
00:00:18.000 --> 00:00:21.000
We are stopping beside the stream.
```

The identifier is optional. It is not shown as caption text. Keep identifiers simple and unique within the file when you use them.

## Use a cue setting carefully

WebVTT cues can include settings after their timing arrow. A setting can position text, but playback controls and screen sizes affect how captions appear. Here `align:start` requests start alignment:

```text
00:00:08.000 --> 00:00:11.000 align:start
The trail bends beside the stream.
```

Most beginner caption files can leave cue settings out and let the player place the text. Do not position captions over important signs or visual details in the video.

## Keep a transcript as a separate alternative

A transcript is a readable text version of the video's important speech and sounds. It can be linked near the video or placed in a disclosure section:

```html
<video controls>
    <source src="media/canopy-walk.mp4" type="video/mp4">
    <track
        src="captions/canopy-walk-en.vtt"
        kind="captions"
        srclang="en"
        label="English captions"
        default>
</video>

<details>
    <summary>Read the video transcript</summary>
    <p>
        The guide follows the raised path, pauses at a stream, and points out
        a fern growing beside the boardwalk. Water runs under the bridge.
    </p>
</details>
```

Captions stay synchronized with playback. The transcript can be read at the visitor's pace. When the video's visual action is essential, include that information in the transcript or in audio description as well.

## Style captions with CSS

Some browsers let a page style caption cues with the `::cue` pseudo-element. Available styling and the appearance of native controls can vary:

```css
video::cue {
    color: white;
    background-color: rgba(0, 0, 0, 0.82);
    font-size: 1rem;
}
```

Keep captions readable with sufficient contrast. Do not style them so small, faint, or decorated that they are difficult to read. Always test with the browser's own caption controls because user settings may change the final appearance.

## Test a caption file

Check captions while watching the entire video:

1. Confirm the `.vtt` path loads and the player offers the expected language.
2. Confirm each cue starts and ends at the right moment.
3. Check spelling, punctuation, speaker names, and sound descriptions.
4. Watch for cues that cover important on-screen text or remain too briefly to read.
5. Test the video with captions on and off, and try the transcript without playing the video.

Automatic caption tools can provide a draft, but names, accents, punctuation, and sounds can be wrong. Review and correct generated text before publishing it.

## Common mistakes

- Missing or misspelling the required `WEBVTT` header.
- Using a dash or arrow other than `-->` between timestamps.
- Putting text before the `WEBVTT` header or forgetting the blank line before the first cue.
- Using an end time that comes before a cue's start time.
- Forgetting the blank line between cues.
- Pointing `src` at the video instead of the `.vtt` file.
- Setting the wrong `kind`, language code, or visible label.
- Assuming a transcript file will automatically appear as synchronized captions.
- Leaving automatic captions unreviewed.
- Describing speech but leaving out a sound that changes the meaning of the scene.

## Exercises

1. Explain the difference between synchronized captions and a transcript.
2. Write the required first line of a WebVTT file.
3. Write one cue from 4 seconds to 7.25 seconds with a short sentence.
4. Explain what the arrow `-->` separates in a cue timing line.
5. Add a blank line between two caption cues.
6. Add an English caption track to a video using `<track>`.
7. Explain the purpose of `src`, `kind`, `srclang`, `label`, and `default`.
8. Choose `captions` or `subtitles` for text that translates English speech into Spanish. Explain why.
9. Write a WebVTT cue that identifies a speaker named Rowan.
10. Add a cue for an important sound that happens before the guide speaks.
11. Explain what makes a cue's start and end times invalid.
12. Add a cue identifier and explain whether viewers see it as caption text.
13. Correct a `.vtt` file that starts with a blank line before `WEBVTT`.
14. Describe two checks to make while watching captions with the video.
15. Write a caption cue with two readable lines.
16. Explain why automatically generated captions should be reviewed.
17. Add a transcript link or disclosure section beside a video.
18. Explain why a caption should not cover important words in the video image.
19. Add a Spanish subtitle track alongside an English caption track.
20. Write a cue with an `align:start` setting and describe what it requests.

## Coding challenges

### Challenge 1 - Caption the canopy introduction

Write a WebVTT file with at least five cues for a short guided canopy walk. Include the guide's dialogue and two sounds that matter to the scene. Add the track to a video and check every cue against the timeline.

### Challenge 2 - Add a translated subtitle

Create an English caption track and a Spanish subtitle track for the same video. Use the right `kind`, `srclang`, and `label` for each file. Keep translated dialogue aligned with the original speech.

### Challenge 3 - Transcript and visual description

Create a video page with captions and a transcript. Include an important visual action in the transcript that cannot be understood from dialogue alone.

### Challenge 4 - Repair a broken WebVTT file

Start with a file containing a misspelled header, missing cue separator, and one reversed time range. Correct the file and write down how you found each problem.

### Challenge 5 - Caption review checklist

Prepare a checklist for reviewing a full video caption file. Include timing, readable cue length, dialogue accuracy, speaker identification, important sound descriptions, language labels, and file paths.

## Quick review

- WebVTT is a plain-text format for timed captions, subtitles, and other text tracks.
- A caption file begins with `WEBVTT`, then cues with start and end timestamps separated by `-->`.
- Separate cues with blank lines and keep each cue synchronized to the actual media.
- Use `<track>` to connect a `.vtt` file to a video.
- `kind`, `srclang`, and `label` describe a track's purpose and language.
- Captions include dialogue and important sounds. Subtitles usually translate dialogue.
- Review automatically generated captions, and provide transcripts or visual descriptions when useful.
- Styling is optional. Test captions with the browser's playback controls and different screen sizes.

| [Previous: Build a Guided Trail Video Page](085-build-a-guided-trail-video-page.md) | [Next: Build a Field Recording Listening Room](087-build-a-field-recording-listening-room.md) |
| --- | ---: |

## References

- [track element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/track)
