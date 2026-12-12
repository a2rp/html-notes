| [Previous: Build the Afterlight Observatory Homepage](058-build-the-afterlight-observatory-homepage.md) | [Next: Give Page Content Clear Meaning with Semantic HTML](060-give-page-content-clear-meaning-with-semantic-html.md) |
| --- | ---: |

# 059 - Present Code and Computer Input Clearly

**Main idea:** HTML has different elements for code, keyboard input, program output, variables, and text whose spacing must be preserved. Choose the element that describes what the text means.

**Prerequisites:** Chapters 001 to 058

## Choose the right element

These elements can look similar in a browser, but they describe different kinds of text.

| Element | Use it for | Example content |
| --- | --- | --- |
| `<code>` | A piece of program code | `const total = 4;` |
| `<kbd>` | Keys or text a person enters | `Ctrl + S` |
| `<samp>` | Output returned by a program | `Saved successfully` |
| `<var>` | A variable name in code or a formula | `total` |
| `<pre>` | Text that should keep its spaces and line breaks | A multi-line code sample |

The browser may give these elements a monospace font by default, but the important part is their meaning. CSS can change their appearance without changing what they represent.

## Mark a short code expression

Use `<code>` for a short piece of code inside a sentence.

~~~html
<p>Use <code>document.title</code> to read the current page title.</p>
~~~

More examples:

~~~html
<p>The CSS value <code>display: grid</code> creates a grid container.</p>
<p>Call <code>showMessage()</code> after the form is submitted.</p>
<p>The class selector is written as <code>.notice-card</code>.</p>
~~~

`<code>` does not preserve repeated spaces or line breaks by itself. It is usually an inline element for a short expression.

## Show a multi-line code block

Place `<code>` inside `<pre>` when the line breaks and indentation matter.

~~~html
<pre><code>const first = 8;
const second = 5;
const total = first + second;

console.log(total);</code></pre>
~~~

`<pre>` preserves the whitespace in its text. `<code>` identifies the contents as code. Together they describe a formatted code block.

Another example with indentation:

~~~html
<pre><code>function makeLabel(name) {
    return `Welcome, ${name}`;
}

console.log(makeLabel("Ravi"));</code></pre>
~~~

Keep the code lines inside the `<code>` element. Indentation in the sample is part of the text and will be displayed.

## Display HTML code as text

If you place `<h1>` directly in an HTML document, the browser treats it as a heading. To show the tag itself as text, write its angle brackets as character references.

~~~html
<pre><code>&lt;h1&gt;A small garden&lt;/h1&gt;
&lt;p&gt;The first seedlings are ready.&lt;/p&gt;</code></pre>
~~~

The browser displays the angle brackets but does not create a heading or paragraph from them.

Use these character references when displaying HTML markup:

| Character to display | Write in HTML text |
| --- | --- |
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |
| `"` | `&quot;` when the quote needs to be written as a character reference |
| `'` | `&#39;` when the apostrophe needs to be written as a character reference |

The ampersand must be escaped first when you want to display a character reference literally. For example, to show the text `&lt;`, write `&amp;lt;`.

## Mark keyboard input with kbd

Use `<kbd>` for a key, key combination, or text that the reader should enter.

~~~html
<p>Save your changes with <kbd>Ctrl</kbd> + <kbd>S</kbd>.</p>
<p>Open the browser search with <kbd>Ctrl</kbd> + <kbd>F</kbd>.</p>
<p>Enter your project folder name: <kbd>garden-journal</kbd></p>
~~~

The element gives the instruction a clear meaning. Its visual style can be adjusted with CSS.

~~~html
<p>On a Mac, press <kbd>Command</kbd> + <kbd>S</kbd> to save.</p>
<p>Press <kbd>Escape</kbd> to close the dialog.</p>
<p>Type <kbd>yes</kbd> and press <kbd>Enter</kbd>.</p>
~~~

Use the key names that match the instructions for the reader's platform when possible.

## Show program output with samp

Use `<samp>` for text returned by a computer program or command.

~~~html
<p>Build result: <samp>Build completed successfully.</samp></p>
~~~

Program output can also be displayed as a block:

~~~html
<p>The terminal prints:</p>
<pre><samp>Starting local server...
Server ready at http://localhost:5173
Press Ctrl+C to stop.</samp></pre>
~~~

The `<samp>` element describes the output. The `<pre>` element preserves its line breaks. Use both when the output is multi-line.

More output examples:

~~~html
<p><samp>File saved.</samp></p>
<p><samp>Error: the requested page could not be found.</samp></p>
<pre><samp>Items found: 3
Items updated: 2
Items skipped: 1</samp></pre>
~~~

## Mark variables with var

Use `<var>` for a variable in an explanation, code sample description, or mathematical expression.

~~~html
<p>In the expression <var>area</var> = <var>width</var> * <var>height</var>, each word represents a value.</p>
~~~

Variables may be written inside code too:

~~~html
<p>The function receives <var>userName</var> and returns a greeting.</p>
<p>Increase <var>pageSize</var> to show more results.</p>
~~~

When you show the actual code expression, use `<code>`. Use `<var>` when the variable itself is being discussed as a variable.

~~~html
<p>In <code>const price = 12;</code>, <var>price</var> is the variable name.</p>
~~~

## Combine code, keyboard input, and output

Technical instructions often describe an action, a command, and its result. Mark each part according to its role.

~~~html
<p>Open the terminal and enter <kbd>npm run build</kbd>.</p>
<p>If it works, the terminal displays <samp>Build completed successfully.</samp></p>
~~~

Here, the command is user input and the success message is program output.

~~~html
<p>Run <kbd>node app.js</kbd> from the project folder.</p>
<pre><samp>Server listening on port 3000</samp></pre>
<p>The server reads the port from <var>PORT</var>.</p>
~~~

The output is shown in a preformatted block. The variable name in the explanation is marked separately.

## Style code examples with CSS

Semantic elements do not require special colors or borders. Add styles to make code blocks comfortable to read.

~~~html
<pre class="code-sample"><code>const greeting = "Hello";
console.log(greeting);</code></pre>
~~~

~~~css
.code-sample {
    max-width: 100%;
    overflow-x: auto;
    padding: 1rem;
    border: 1px solid #d2d2d2;
    border-radius: 0.5rem;
    background: #f5f5f5;
    color: #202020;
    line-height: 1.6;
}

.code-sample code {
    font-family: Consolas, "Courier New", monospace;
    white-space: pre;
}
~~~

The preformatted area can scroll horizontally if a code line is too long. This keeps a long line from stretching the entire page.

To let long lines wrap instead of scrolling, use `white-space: pre-wrap`:

~~~css
.code-sample code {
    white-space: pre-wrap;
    overflow-wrap: anywhere;
}
~~~

This keeps line breaks and repeated spaces while allowing long content to wrap. Choose scrolling or wrapping based on the type of sample and how people will read it.

You can also style inline input and output without changing their meaning:

~~~css
kbd {
    padding: 0.12em 0.4em;
    border: 1px solid #888;
    border-radius: 0.25rem;
    background: #f2f2f2;
    font-family: Consolas, "Courier New", monospace;
}

samp {
    color: #225d3b;
    font-family: Consolas, "Courier New", monospace;
}

var {
    font-family: Georgia, "Times New Roman", serif;
}
~~~

Style elements consistently so readers can tell code, key presses, and output apart.

## Understand whitespace behavior

HTML normally collapses runs of spaces and line breaks in regular text. `<pre>` preserves them, including indentation and blank lines.

~~~html
<p>This sentence
    continues on the same rendered line.</p>

<pre>This line
    keeps its indentation.

This is a separate line.</pre>
~~~

Use `<pre>` when the spacing is meaningful, such as code, console output, or a small text diagram. Do not use it to create page spacing or indentation. CSS should control layout and margins.

The `<code>` element identifies code but does not preserve whitespace on its own:

~~~html
<p>Inline example: <code>let count = 1;</code></p>
~~~

For a multi-line code sample, put it inside `<pre>`:

~~~html
<pre><code>let count = 1;
count = count + 1;</code></pre>
~~~

## Know what these elements do not do

- `<code>` does not run or validate the code.
- `<kbd>` does not detect whether a key was pressed.
- `<samp>` does not generate program output.
- `<var>` does not create or update a programming variable.
- `<pre>` preserves text spacing, but it does not add syntax highlighting.
- CSS can change how these elements look, but it does not change their meaning.

They describe content. JavaScript, a programming language, or other tools provide behavior when a page needs it.

## Common mistakes

- Using `<pre>` without `<code>` for a code sample and losing the code meaning.
- Using `<code>` for a keyboard shortcut instead of `<kbd>`.
- Using `<samp>` for a command that the reader should type.
- Expecting `<code>` by itself to keep indentation and new lines.
- Writing a literal `<` in an HTML code sample instead of `&lt;`.
- Using spaces or line breaks for visual page layout instead of CSS.
- Adding a long code line that makes the entire page wider.
- Styling every technical element the same when readers need to distinguish input and output.
- Treating these elements as a security feature. They describe text and do not sanitize untrusted input.

## Exercises

1. Mark `console.log("Ready")` as inline code inside a sentence.
2. Wrap a three-line code sample with `<pre>` and `<code>`.
3. Write a paragraph that asks the reader to press `Ctrl + S` using `<kbd>`.
4. Show a terminal success message with `<samp>`.
5. Show a three-line error report inside `<pre>` and `<samp>`.
6. Mark `temperature` as a variable in an explanatory sentence.
7. Identify whether `npm run dev` is user input or program output, then mark it correctly.
8. Display `<button>Save</button>` as text inside a code block using character references.
9. Explain what `&amp;lt;` displays and why it is needed to show the literal text `&lt;`.
10. Add a blank line and indentation to a code block and check that the browser preserves them.
11. Add horizontal scrolling to a long code block without causing the page itself to scroll sideways.
12. Change a code sample to `white-space: pre-wrap` and compare the result.
13. Write a short formula using `<var>` for each variable.
14. Explain why `<code>` does not make a program run.
15. Repair a sample where keyboard input, code, and output have been marked with the wrong elements.

## Coding challenges

### Challenge 1 - Terminal setup guide

Write a short setup guide with commands to type, one keyboard shortcut, and the output a successful command prints. Mark each kind of content with the right element.

### Challenge 2 - HTML snippet library

Create a page with three HTML snippets. Display each snippet as text by escaping its angle brackets. Put every multi-line snippet inside `<pre><code>`.

### Challenge 3 - Formula explainer

Explain how a rectangle's area is calculated. Use `<var>` for its width, height, and area. Include a matching code expression inside `<code>`.

### Challenge 4 - Troubleshooting output

Build a help page with an error message, a recommended command, and the expected success response. Use `<samp>` for output and `<kbd>` for user input.

### Challenge 5 - Responsive code handbook

Create a small code handbook with an inline example, two multi-line examples, a keyboard shortcut, and a console result. Add CSS so code blocks remain readable on a narrow screen.

## Quick review

- `<code>` marks program code, usually inline.
- `<pre>` preserves spaces and line breaks.
- `<kbd>` marks keys or text a reader enters.
- `<samp>` marks output from a program.
- `<var>` marks a variable in code or a formula.
- Combine `<pre>` and `<code>` for a multi-line code block.
- Escape `<` as `&lt;` when you need to display markup as text.
- Use CSS to style technical examples and keep long lines from widening the page.

| [Previous: Build the Afterlight Observatory Homepage](058-build-the-afterlight-observatory-homepage.md) | [Next: Give Page Content Clear Meaning with Semantic HTML](060-give-page-content-clear-meaning-with-semantic-html.md) |
| --- | ---: |

## References

- [code element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/code)
