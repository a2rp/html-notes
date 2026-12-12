| [Previous: Show Special Characters with HTML Entities](065-show-special-characters-with-html-entities.md) | [Next: Add Emoji to HTML Pages](067-add-emoji-to-html-pages.md) |
| --- | ---: |

# 066 - Add Useful Symbols to HTML Text

**Main idea:** Symbols such as arrows, currency marks, mathematical operators, and Greek letters are Unicode characters. Write them directly in a UTF-8 page or use a named or numeric character reference when that makes the source easier to understand.

**Prerequisites:** Chapters 001 to 065

## What counts as a symbol?

A symbol is a character that represents an idea, value, direction, operation, or other information. Examples include the euro sign `€`, a right arrow `→`, the summation sign `∑`, and the Greek letter `π`.

HTML pages can include symbols as ordinary Unicode text:

```html
<p>Meet me at the station → platform 4.</p>
<p>Each ticket costs €8.</p>
```

You can also write many symbols with character references. This can help when the character is hard to type or when the reference makes the source clearer.

```html
<p>Meet me at the station &rarr; platform 4.</p>
<p>Each ticket costs &euro;8.</p>
```

The direct character and its reference display the same symbol in the browser. Character references are covered in more detail in Chapter 065.

## Understand the three ways to write a symbol

A symbol can be written as a direct Unicode character, as a named reference, or as a numeric reference.

```html
<p>Direction: →</p>
<p>Direction: &rarr;</p>
<p>Direction: &#8594;</p>
<p>Direction: &#x2192;</p>
```

These lines all represent the right arrow. The decimal form `&#8594;` and hexadecimal form `&#x2192;` use its Unicode code point. The named form `&rarr;` is often easier to recognize.

Not every Unicode character has a named HTML reference. A direct character or numeric reference can still represent it when the document uses an appropriate character encoding and the reader's font can display it.

## Use common currency and mark symbols

Currency and mark symbols often appear in prices, credits, and publication details.

| Symbol | Named reference | Decimal reference | Example meaning |
| --- | --- | --- | --- |
| `€` | `&euro;` | `&#8364;` | Euro |
| `£` | `&pound;` | `&#163;` | Pound |
| `¥` | `&yen;` | `&#165;` | Yen |
| `¢` | `&cent;` | `&#162;` | Cent |
| `©` | `&copy;` | `&#169;` | Copyright mark |
| `®` | `&reg;` | `&#174;` | Registered mark |
| `™` | `&trade;` | `&#8482;` | Trademark mark |

```html
<p>Notebook: &pound;6</p>
<p>Day pass: &euro;12</p>
<p>All prices include tax.</p>
<small>Copyright &copy; 2026 North Window Press.</small>
```

The symbol shows the currency or mark, but the surrounding words still provide useful context. Do not use a currency symbol by itself if readers may not know what the amount means.

## Show directions with arrow symbols

Arrows can show direction or a relationship in a diagram or short instruction.

| Symbol | Named reference | Decimal reference |
| --- | --- | --- |
| `←` | `&larr;` | `&#8592;` |
| `↑` | `&uarr;` | `&#8593;` |
| `→` | `&rarr;` | `&#8594;` |
| `↓` | `&darr;` | `&#8595;` |
| `↔` | `&harr;` | `&#8596;` |

```html
<p>Library entrance &rarr; follow the blue path.</p>
<p>North &uarr; toward the hill</p>
<p>Platform 2 &larr; platform 3</p>
```

If an arrow is the only thing that explains what a control does, some readers may not understand it. Add a text label to important instructions and buttons:

```html
<button type="button" aria-label="Go to the previous photo">&larr;</button>
<button type="button" aria-label="Go to the next photo">&rarr;</button>
```

The accessible labels explain the actions. If the visible button already has clear text, the arrow can be decorative instead:

```html
<a href="next-page.html">Next page <span aria-hidden="true">&rarr;</span></a>
```

## Use mathematical operators and set symbols

Mathematical symbols can make a formula or a short explanation compact. Use them when the intended meaning is clear, and pair unfamiliar notation with words.

| Symbol | Named reference | Meaning |
| --- | --- | --- |
| `×` | `&times;` | Multiplication |
| `÷` | `&divide;` | Division |
| `±` | `&plusmn;` | Plus or minus |
| `≠` | `&ne;` | Not equal to |
| `≤` | `&le;` | Less than or equal to |
| `≥` | `&ge;` | Greater than or equal to |
| `∞` | `&infin;` | Infinity |
| `∑` | `&sum;` | Summation |
| `∏` | `&prod;` | Product |
| `∈` | `&isin;` | Is a member of |
| `∉` | `&notin;` | Is not a member of |
| `√` | `&radic;` | Square root sign |

```html
<p>8 &times; 7 = 56</p>
<p>For a valid result, the score must be &ge; 10.</p>
<p>The sequence continues without end: 1, 2, 3, &hellip;</p>
```

For a complex formula, use semantic surrounding text or a properly formatted math solution. A string of symbols with no explanation may not be easy for every reader to interpret.

## Write Greek letters

Greek letters are common in science, mathematics, and engineering. Names are case-sensitive, and uppercase and lowercase letters have different symbols.

| Letter | Named reference | Letter | Named reference |
| --- | --- | --- | --- |
| `Α` | `&Alpha;` | `α` | `&alpha;` |
| `Β` | `&Beta;` | `β` | `&beta;` |
| `Γ` | `&Gamma;` | `γ` | `&gamma;` |
| `Δ` | `&Delta;` | `δ` | `&delta;` |
| `Θ` | `&Theta;` | `θ` | `&theta;` |
| `Λ` | `&Lambda;` | `λ` | `&lambda;` |
| `Π` | `&Pi;` | `π` | `&pi;` |
| `Σ` | `&Sigma;` | `σ` | `&sigma;` |
| `Ω` | `&Omega;` | `ω` | `&omega;` |

```html
<p>The angle is &theta;.</p>
<p>The circle measurement uses &pi;.</p>
<p>The change in temperature is &Delta;T.</p>
```

For `&Alpha;`, the capital `A` begins the uppercase name. For `&alpha;`, the lowercase `a` begins the lowercase name. Preserve the exact capitalization.

## Show fractions and number forms

Common fractions have named references. For less common fractions, direct Unicode or a numeric reference may be useful.

| Symbol | Named reference | Decimal reference |
| --- | --- | --- |
| `¼` | `&frac14;` | `&#188;` |
| `½` | `&frac12;` | `&#189;` |
| `¾` | `&frac34;` | `&#190;` |
| `⅓` | `&frac13;` | `&#8531;` |
| `⅔` | `&frac23;` | `&#8532;` |
| `⅛` | `&frac18;` | `&#8539;` |

```html
<p>Use 1&frasl;2 cup of oats.</p>
<p>The jar is about &frac34; full.</p>
```

The slash-style fraction `1/2` is also clear in many contexts. Choose a form that stays understandable when read aloud and when displayed on small screens.

## Use playing-card and decorative symbols with care

HTML includes named references for the four playing-card suits:

| Symbol | Named reference |
| --- | --- |
| `♠` | `&spades;` |
| `♣` | `&clubs;` |
| `♥` | `&hearts;` |
| `♦` | `&diams;` |

```html
<p>Card suits: &spades; &hearts; &clubs; &diams;</p>
```

Symbols can be decorative or they can carry information. If color or shape is the only way to distinguish important values, add text labels too.

```html
<ul>
    <li><span aria-hidden="true">&hearts;</span> Hearts: 4 cards</li>
    <li><span aria-hidden="true">&spades;</span> Spades: 3 cards</li>
</ul>
```

Here, the words provide the meaning and the suit symbols are decorative for assistive technology.

## Pick direct characters or references

Both choices can be correct. Pick the one that keeps the page readable and dependable.

| Choice | Good fit when | Example |
| --- | --- | --- |
| Direct Unicode character | The file uses UTF-8 and the symbol is easy to read in the source | `Temperature: 18°C` |
| Named reference | The reference name makes the source's meaning clearer | `Cost: &euro;8` |
| Numeric reference | You know the code point or need a character without a convenient name | `& #x2192;` without the space between `&` and `#` |

For common writing, UTF-8 lets you type many symbols directly. Use references when they improve clarity or when a character could be confused with HTML syntax. Check your editor's encoding if characters turn into boxes or question marks.

## Remember that symbols depend on fonts

The browser asks the available font to draw each character. A font may not contain every symbol. The browser then tries a fallback font. The same symbol can look slightly different across operating systems and devices.

```css
.symbol-example {
    font-family: "Segoe UI Symbol", "Noto Sans Symbols", sans-serif;
    font-size: 1.5rem;
}
```

Font choice can change how a symbol looks, but it cannot add meaning to an unclear symbol. Write a short text label when a symbol is important to understanding the content.

## Build a small symbol reference card

This example groups symbols with text labels so readers can understand each one.

```html
<section aria-labelledby="symbol-card-title">
    <h2 id="symbol-card-title">Quick symbol guide</h2>
    <dl>
        <dt><span aria-hidden="true">&rarr;</span> Right arrow</dt>
        <dd>Continue to the next stop.</dd>

        <dt><span aria-hidden="true">&deg;</span> Degree sign</dt>
        <dd>Show a temperature or angle.</dd>

        <dt><span aria-hidden="true">&copy;</span> Copyright sign</dt>
        <dd>Identify a copyright notice.</dd>
    </dl>
</section>
```

The symbols are hidden from assistive technology in this example because nearby words already describe them. If a symbol conveys information that the text does not provide, do not hide it.

## Exercises

1. Explain the difference between a symbol and a character reference.
2. Write a right arrow as a direct character, a named reference, and a decimal reference.
3. Write examples using the euro, pound, copyright, and degree symbols.
4. What is the difference between uppercase `&Alpha;` and lowercase `&alpha;`?
5. Write the HTML for multiplication and division expressions using the proper operators.
6. Add an accessible label to a button whose visible content is only a left arrow.
7. Rewrite an instruction that uses only an arrow so its meaning is clear without the arrow.
8. Name three common fractions with named references.
9. Give an example of using Greek letters in a science note.
10. Explain why a UTF-8 file can contain a directly typed symbol.
11. What may happen if the selected font does not contain a requested symbol?
12. Explain why important information should not be conveyed by color or symbol shape alone.
13. Identify which symbols in the quick symbol guide are hidden from assistive technology and why.
14. Replace a row of repeated spaces used for alignment with semantic HTML and CSS.
15. Pick one symbol and write its named and numeric forms. Explain which is easier for you to read in source code.

## Coding challenges

### Challenge 1 - Currency label list

Create a price list with at least five items in three currencies. Pair each price with a text label so the currency is clear, and use symbols or references consistently.

### Challenge 2 - Directions without ambiguity

Build a short route card with arrow symbols. Include enough written labels that the route still makes sense if a reader does not recognize the arrows.

### Challenge 3 - Math symbol mini-lesson

Write a short beginner page explaining at least six math symbols. Show each symbol, its name, and an example inside a definition list or table.

### Challenge 4 - Greek letter field note

Create a science note that uses at least four Greek letters. Include both uppercase and lowercase examples, and explain what each letter represents in your sample.

### Challenge 5 - Test symbol rendering

Create a symbol page with direct Unicode characters and character references. Open it on two devices or browsers if available. Record any visual differences and add text labels for symbols whose meaning might not be obvious.

## Quick review

- Symbols are Unicode characters that can be written directly or as references.
- Named references are readable, but not every symbol has a named reference.
- Numeric references use decimal or hexadecimal code points.
- Preserve case in names such as `&Alpha;` and `&alpha;`.
- Add text labels when symbols carry important meaning.
- Fonts and devices can render the same symbol differently.
- Use semantic HTML and CSS for organization and layout, not strings of symbols or spaces.
- UTF-8 supports direct use of many symbols in HTML source.

| [Previous: Show Special Characters with HTML Entities](065-show-special-characters-with-html-entities.md) | [Next: Add Emoji to HTML Pages](067-add-emoji-to-html-pages.md) |
| --- | ---: |

## References

- [HTML entities](https://developer.mozilla.org/en-US/docs/Glossary/Character_reference)
