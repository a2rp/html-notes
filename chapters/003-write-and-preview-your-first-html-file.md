| [Previous: Practice Building and Reading an HTML Page](002-practice-building-and-reading-an-html-page.md) | [Next: Build a Useful Page with Basic HTML Elements](004-build-a-useful-page-with-basic-html-elements.md) |
| --- | ---: |

# 003 - Write and Preview Your First HTML File

**Course section:** HTML foundations  
**Prerequisites:** Chapter 001 - HTML Gives Content Its Structure  
**Core idea:** Write HTML as plain text, save it with an HTML file extension, and open that file in a browser to see the page.

## What you will learn

- What a text editor does when you write HTML.
- How a code editor differs from a word processor and a browser.
- How to create and save an `.html` file.
- How to open a local HTML file in a browser.
- How to make a change, save it, and refresh the page.
- How to find common file and preview mistakes.

## Choose a place to write

HTML is text, so you can write it in a plain text editor. A code editor is a text editor with features that make code easier to work with, such as colored syntax, indentation, and suggestions. A basic HTML page does not require a special editor.

| Tool | What it does |
| --- | --- |
| Plain text editor | Lets you type and save the HTML source as text |
| Code editor | Adds helpful editing features while still saving text files |
| Browser | Reads the saved HTML file and displays the page |
| Word processor | Formats documents for reading and printing, and may add formatting that is not HTML |

Use a plain text editor or a code editor. Do not use a word processor for an HTML source file. A word processor may store formatting and document data alongside your text, which makes the result different from the HTML you intended to write.

An editor does not need to be expensive or complicated. Start with an editor already available on your computer. You can switch to a code editor later when its extra features are useful.

## Create a folder and an HTML file

Keep the files for one practice page together. For example, create a folder named `html-first-page` and create a file named `index.html` inside it:

~~~text
html-first-page/
└── index.html
~~~

The name `index.html` is a common starting name for a web page. The important part for this exercise is that the file ends in `.html`.

## Type a complete page

Open `index.html` in your text editor and type this example:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Harbor Street Bakery</title>
    </head>
    <body>
        <h1>Harbor Street Bakery</h1>
        <p>Fresh bread is ready every morning.</p>

        <h2>Today's special</h2>
        <p>Try the rosemary and potato loaf.</p>
    </body>
</html>
~~~

The editor shows the HTML source. It does not show the final page design. The browser will read this text and display a heading, paragraphs, and a second heading.

## Save it with the right name

Save the file in the `html-first-page` folder and use this exact name:

~~~text
index.html
~~~

For this course, use the `.html` extension consistently. `.htm` is also recognized by browsers, but using one extension avoids confusion.

Check the actual filename after saving. Some editors or save dialogs can add `.txt`, leaving a file such as `index.html.txt`. That is a text file whose full name does not end in `.html`.

If you use a Save As dialog, check these details:

- The folder is `html-first-page`.
- The filename is `index.html`.
- The file type is plain text if the editor asks you to choose one.
- The text encoding is UTF-8 if the editor shows an encoding option.

UTF-8 supports the characters used by many languages. If text appears as strange symbols, check the file encoding and make sure the editor saved the latest version.

## Open the saved file in a browser

After saving, open `index.html` in a browser. Common ways to do this include:

- Double-click the file in your file manager.
- Right-click the file and choose a browser from **Open with**.
- Drag the file into an open browser window.

The browser address may begin with `file://`. That means the browser is displaying a file stored on your computer. A small HTML page like this does not need a web server or a build command.

You should see:

- `Harbor Street Bakery` as the main page heading.
- A sentence about fresh bread.
- `Today's special` as a smaller heading.
- A sentence describing the loaf.

The browser tab should show `Harbor Street Bakery`, which comes from the `title` element. The title is not the same as the visible `h1` heading, even though this example uses the same words for both.

## Edit, save, and preview again

The editor and browser have different jobs. The editor changes the source file. The browser displays the saved file. A simple editing cycle is:

1. Change a sentence in the editor.
2. Save `index.html`.
3. Return to the browser.
4. Refresh the page.
5. Check that the visible page changed.

For example, replace:

~~~html
<p>Fresh bread is ready every morning.</p>
~~~

with:

~~~html
<p>Our first trays leave the oven at 7:30.</p>
~~~

Save and refresh. The old sentence should be replaced by the new one. If it does not change, confirm that you edited the same file the browser opened, then save and refresh again.

Changing only the document title is another useful check:

~~~html
<title>Harbor Street Bakery | Daily Menu</title>
~~~

After saving and refreshing, look at the browser tab. The page heading remains `Harbor Street Bakery` because its `h1` element was not changed.

## Local files and online editors

A local editor saves files on your computer. This is useful when you want to keep your work in folders and continue even without an internet connection.

An online editor lets you type code in a browser and often shows a preview beside it. It can be convenient for a quick experiment, but the page may only exist in that service until you export or save it. Keep a local copy when you want to retain your practice work.

Both types of editor help you write text. The browser still needs HTML source to display a page. For this chapter, use a local `index.html` file so you can learn the connection between the file you save and the page you open.

## Common problems and fixes

### The browser displays the HTML code as text

Check that the actual filename ends in `.html`, not `.txt`. Also check that you opened the saved file in a browser rather than opening it in your text editor.

### The browser shows an older version

Save the file in the editor, then refresh the browser. If you have two files with similar names, check the browser address and make sure you are editing that same file.

### The browser tab shows an unexpected title

Check the text inside the `title` element in the `head`. The visible page heading is controlled separately by the heading element in the `body`.

### The page is blank or partly missing

Check that the file was saved, the HTML tags are spelled correctly, and the visible elements are inside `body`. Look for missing closing tags such as `</p>` or `</h1>`.

### The editor adds strange formatting

Make sure the file is being edited as plain text. If you started in a word processor, create a plain text file in a text editor and put the HTML there.

## Practice

### Task 1 - Change the page subject

Replace the bakery name with a place or activity you like. Update both the `title` and `h1` elements, then save and refresh.

### Task 2 - Add two pieces of content

Add a new `h2` section and two paragraphs beneath it. Give the section a heading that describes both paragraphs.

### Task 3 - Test the title separately

Change the `title` text without changing the `h1`. Save and refresh. Identify where each value appears.

### Task 4 - Add another page file

Create `menu.html` in the same folder. Add a complete document with a different title and one heading. Open it in the browser. Notice that each file can be opened as its own page.

### Task 5 - Find a hidden extension

Inspect the filename shown by your file manager or editor. Make sure it is really `index.html` and not `index.html.txt`.

## Quick self-check

1. What is the job of a text editor?
2. Which tool displays the saved HTML page?
3. Why should you avoid writing source HTML in a word processor?
4. Which file extension are you using for this course?
5. What should you do in the browser after saving a change?
6. Where does the browser get the tab title?
7. Does a basic local HTML page need a build command before you can open it?

## Summary

- A text editor writes the HTML source, and a browser displays the saved page.
- A code editor adds helpful features, but basic HTML only needs a plain text file.
- Save the page with the `.html` extension and keep its filename clear.
- Save changes in the editor and refresh the browser to preview them.
- The browser tab title comes from `title`; the visible page heading comes from an element in `body`.
- A simple local HTML page can be opened directly in a browser.

| [Previous: Practice Building and Reading an HTML Page](002-practice-building-and-reading-an-html-page.md) | [Next: Build a Useful Page with Basic HTML Elements](004-build-a-useful-page-with-basic-html-elements.md) |
| --- | ---: |

## References

- [Getting started with HTML](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax)
