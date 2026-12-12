| [Previous: Check Form Entries Before Submission](079-check-form-entries-before-submission.md) | [Next: Reserve a Place on a Guided Bird Walk](081-reserve-a-place-on-a-guided-bird-walk.md) |
| --- | ---: |

# 080 - Show Task Progress and Measurements

**Main idea:** Use `<progress>` to show how much of a task is complete. Use `<meter>` to show a measurement inside a known range.

**Prerequisites:** Chapters 001 to 079

## Two bars with different jobs

HTML has two elements that can look like a horizontal bar, but they describe different things:

- `<progress>` represents work moving toward completion, such as a file upload or a set of setup steps.
- `<meter>` represents a value inside a known range, such as battery charge, storage use, or a score.

Ask what the number means. If it answers "How much of this task is finished?", use `<progress>`. If it answers "Where does this measurement sit in its range?", use `<meter>`.

The browser draws both elements. Their appearance can differ by browser and operating system, so also provide a clear text label and value.

## Show task completion with `<progress>`

The `value` is the amount completed. The `max` is the total amount. Here the task is 3 out of 5 steps complete:

```html
<label for="setup-progress">Setup progress</label>
<progress id="setup-progress" value="3" max="5">3 of 5 steps</progress>
<p>3 of 5 setup steps are complete.</p>
```

The bar is three fifths full. The text inside the element is fallback text for browsers that do not support `<progress>`. The paragraph gives people a visible numeric status in browsers that draw only the bar.

### Use a percentage range

When `max` is 100, the value can directly represent a percentage:

```html
<label for="upload-progress">Upload progress</label>
<progress id="upload-progress" value="68" max="100">68%</progress>
<p>68% uploaded</p>
```

Here `value="68"` means 68 of 100 units, so the task is 68% complete. The value does not have to be a percentage. For example, `value="4" max="8"` means half complete.

If `max` is omitted, its default is 1. Set `max` explicitly when a different total makes the example easier to understand. Keep `value` between zero and `max`.

### Show an indeterminate task

Sometimes a task is running but its total duration or amount is unknown. Omit the `value` attribute to show that work is happening without claiming a specific completion amount:

```html
<label for="catalog-loading">Loading the catalog</label>
<progress id="catalog-loading" max="100">Loading</progress>
<p>The catalog is loading. Its completion time is not available yet.</p>
```

Do not write `value="0"` for an indeterminate task. A value of zero means a known task has started and none of it is complete. No `value` means its progress amount is not known.

### Progress does not advance by itself

HTML displays the value you provide. A static progress element does not automatically move. An application needs to update `value` as the task reports progress. The following small example advances a five-step checklist when a button is pressed:

```html
<label for="lesson-progress">Lesson progress</label>
<progress id="lesson-progress" value="0" max="5">0 of 5</progress>
<p id="lesson-status">0 of 5 lessons complete.</p>
<button id="complete-lesson" type="button">Complete one lesson</button>

<script>
    const progress = document.querySelector("#lesson-progress");
    const status = document.querySelector("#lesson-status");
    const button = document.querySelector("#complete-lesson");

    button.addEventListener("click", () => {
        if (progress.value < progress.max) {
            progress.value += 1;
        }

        status.textContent = `${progress.value} of ${progress.max} lessons complete.`;

        if (progress.value === progress.max) {
            button.disabled = true;
            button.textContent = "All lessons complete";
        }
    });
</script>
```

The progress value and the text status are updated together. In a real upload or download, application code would use progress information from the operation instead of button clicks.

## Measure a value with `<meter>`

The `<meter>` element places a measurement on a scale with a known minimum and maximum. For a score from 0 to 10:

```html
<label for="quiz-score">Quiz score</label>
<meter id="quiz-score" min="0" max="10" value="8">8 out of 10</meter>
<p>Score: 8 out of 10</p>
```

The value 8 is measured against the range from 0 to 10. The meter does not mean that a task is 80% complete. It describes a score.

If `min` and `max` are omitted, the default range is 0 to 1. Specifying the range makes examples clearer:

```html
<label for="storage-used">Storage used</label>
<meter id="storage-used" min="0" max="500" value="320">320 of 500 GB</meter>
<p>320 GB used out of 500 GB.</p>
```

This represents a measurement of used storage. It is not a task progressing toward completion.

## Describe low, high, and optimum values

The optional `low` and `high` values divide the meter's scale into lower, middle, and upper regions. The `optimum` value indicates which part of the scale is preferred. These attributes help the browser interpret whether the current measurement is in a favorable region.

For battery charge, a higher value is better. With a range from 0 to 100, values below 20 are low, values above 80 are high, and the optimum is near 100:

```html
<label for="battery-charge">Battery charge</label>
<meter id="battery-charge"
       min="0"
       max="100"
       low="20"
       high="80"
       optimum="100"
       value="14">14%</meter>
<p>Battery charge: 14%. Connect a charger soon.</p>
```

The values are ordered: `min` is 0, then `low` is 20, then `high` is 80, and `max` is 100. The optimum of 100 is in the upper region. A current value of 14 is in the lower region, far from the preferred region.

### When the middle is best

Some measurements have a preferred value in the middle. For example, this room temperature scale treats the middle region as the target:

```html
<label for="room-temperature">Room temperature</label>
<meter id="room-temperature"
       min="0"
       max="40"
       low="16"
       high="28"
       optimum="22"
       value="23">23 degrees</meter>
<p>Room temperature: 23 degrees. This is within the preferred range.</p>
```

Here the optimum, 22, is between `low` and `high`, so the middle region is preferred. The meter still only displays a value. The paragraph explains what that value means to the person reading the page.

### When a lower value is better

For storage use, a lower amount used can be preferable. Put the optimum in the lower region:

```html
<label for="drive-usage">Drive space used</label>
<meter id="drive-usage"
       min="0"
       max="1000"
       low="600"
       high="900"
       optimum="0"
       value="760">760 of 1000 GB</meter>
<p>760 GB of 1000 GB is used. Plan to free space soon.</p>
```

The low region is preferred because the optimum is below `low`. A value between `low` and `high` is in the middle region, and a value above `high` is in the upper region. Do not rely on color alone to explain this status.

For both elements, choose meaningful values and keep their ranges valid. For a meter, `min` must be less than `max`, and `low` must not be greater than `high`. Keep `value`, `low`, `high`, and `optimum` within the intended scale.

## Choose the right element

| Situation | Element | Why |
| --- | --- | --- |
| A download that is 40% complete | `<progress>` | The download is a task that can finish. |
| A form with 2 of 4 sections complete | `<progress>` | The value describes completed work. |
| A battery at 35% charge | `<meter>` | The value is a measurement on a known scale. |
| A quiz result of 8 out of 10 | `<meter>` | The score is measured within a range. |
| A server's disk space usage | `<meter>` | The value measures usage within capacity. |
| A wait with unknown completion time | `<progress>` without `value` | Work is happening, but its amount is unknown. |

Neither element collects a value from a person. They present status or measurements. Use a form control such as `<input>` when someone needs to enter a value.

## Make the status understandable

Use a `<label>` to name the progress bar or meter. Put a human-readable number or status nearby, especially when the value matters. Bar appearance and colors can vary, and color alone does not explain a status.

```html
<label for="backup-progress">Photo backup</label>
<progress id="backup-progress" value="42" max="60">42 of 60 photos</progress>
<p>42 of 60 photos backed up. 18 remaining.</p>
```

This example identifies the task and describes the amount completed in text. In a dynamic interface, update the status text when the progress value changes.

## Common mistakes

- Using `<meter>` for an upload or other task that is moving toward completion.
- Using `<progress>` to show battery charge, a score, or storage usage.
- Omitting a useful label, leaving people unsure what the bar describes.
- Showing only a color or bar when the exact value matters.
- Assuming a progress bar advances without application code updating its value.
- Giving a determinate progress bar a value greater than its maximum.
- Treating a meter value as a percentage when its minimum and maximum use a different scale.
- Forgetting that omitting `value` means indeterminate progress, while `value="0"` means a known task has no completed work yet.

## Exercises

1. Explain the difference between a task's completion and a measurement within a range.
2. Choose the correct element for a video upload that is 25% complete.
3. Write a labeled progress bar for 6 of 10 onboarding steps.
4. Write a labeled progress bar for a task that is running, but whose completion amount is unknown.
5. Explain the difference between omitting `value` and setting `value="0"` on `<progress>`.
6. A task has completed 18 of 24 units. Write a progress element using those units instead of a percentage.
7. Write a meter for a test score of 42 out of 50.
8. Write a meter for a water tank containing 350 liters, with a capacity of 500 liters.
9. A battery meter uses a range of 0 to 100. Choose `low`, `high`, and `optimum` values for a battery where more charge is better.
10. Write a meter where the middle range is preferred and explain what `optimum` means in your example.
11. A visitor sees a bar but cannot tell what it measures. Add a label and a short text status.
12. Decide whether a value of 0.75 on a meter with no `min` or `max` means 75% of its range. Explain the scale.
13. Describe what application code must do for a determinate progress bar to change while a task runs.
14. Explain why color alone should not be used to communicate a low battery warning.
15. Correct this example so it shows a task that is 4 out of 8 steps complete: `<meter value="4" max="8">`.
16. Correct this example so it measures disk use rather than task completion: `<progress value="320" max="500">`.
17. A progress value is 12 and its maximum is 10. Explain why the values do not describe a valid completion amount and correct them.
18. Create a small comparison list with three situations that need `<progress>` and three that need `<meter>`.

## Coding challenges

### Challenge 1 - Course setup tracker

Create a setup checklist with five steps. Show the current number of completed steps with a labeled `<progress>` element and a readable sentence. Try at least three different completion values.

### Challenge 2 - Indeterminate report loading

Build a report section that displays an indeterminate progress bar while its loading duration is unknown. Include a label and explanatory text. Do not set a `value` attribute.

### Challenge 3 - Battery status panel

Create a battery meter from 0 to 100. Set low and high thresholds and make a high charge the optimum. Add text that states the exact percentage and describes whether the charge is low, moderate, or high.

### Challenge 4 - Storage capacity summary

Show used storage as a meter within a fixed capacity. Include a label, the amount used, total capacity, and a short explanation. State why a meter fits this example better than a progress element.

### Challenge 5 - Interactive lesson counter

Build a five-step lesson counter with a button. Each click should increase the progress value by one and update a visible sentence. Stop at the maximum and disable the button when all five steps are complete.

## Quick review

- `<progress>` shows the completion amount of a task.
- `<meter>` shows a measurement within a known range.
- A `<progress>` without `value` is indeterminate. A value of zero is determinate progress with nothing complete.
- `max` sets the total for progress. `min` and `max` set a meter's measurement range.
- `low`, `high`, and `optimum` describe favorable and unfavorable parts of a meter's range.
- Add a label and readable status text. Do not rely only on the bar's color or appearance.
- Application code must update a progress value when a task advances.

| [Previous: Check Form Entries Before Submission](079-check-form-entries-before-submission.md) | [Next: Reserve a Place on a Guided Bird Walk](081-reserve-a-place-on-a-guided-bird-walk.md) |
| --- | ---: |

## References

- [progress element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/progress)
