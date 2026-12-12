| [Previous: Show Images with Care and Clarity](023-show-images-with-care-and-clarity.md) | [Next: Set Background Images with CSS](025-set-background-images-with-css.md) |
| --- | ---: |

# 024 - Make Parts of an Image Clickable

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 023

**Core idea:** An HTML image map places invisible clickable regions over one image. Connect an `<img>` to a named `<map>`, then describe each region with an `<area>` element.

## What you will learn

- Connect an image to a map with `usemap` and `name`.
- Create clickable rectangular, circular, and polygonal areas.
- Understand how the `coords` values locate each region.
- Give each clickable area clear alternative text and a useful destination.
- Provide ordinary links as another way to reach each destination.
- Check that map areas still match the image when its displayed size changes.

## What is an image map?

An image map lets different parts of a single image lead to different destinations. For example, a visitor map could send someone to a pier page when they click the pier, or to a garden page when they click a garden area.

An image map is made from three parts:

1. An `<img>` element displays the image and names the map with `usemap`.
2. A `<map>` element has a `name` that matches the image's `usemap` value.
3. One or more `<area>` elements define clickable shapes and their destinations.

The image itself does not show the clickable boundaries. The coordinates in the HTML define where those boundaries sit.

## Connect an image to a named map

The `usemap` attribute begins with `#`. The map's `name` value uses the same name without `#`:

~~~html
<img
    src="images/northstar-garden-map.png"
    alt="Illustrated map showing the north gate, fountain, and glasshouse"
    usemap="#garden-map"
    width="600"
    height="360"
>

<map name="garden-map">
    <!-- Clickable areas go here. -->
</map>
~~~

Here, `usemap="#garden-map"` connects the image to `<map name="garden-map">`. If the names do not match, the browser cannot connect the image and its areas.

The `#` belongs in `usemap`, not in the `name` value. Give each image map a name that is unique on the page.

## Add a clickable area

An `<area>` describes a shape inside the image. Use `href` to say where that shape leads and `alt` to describe the link:

~~~html
<map name="garden-map">
    <area
        shape="rect"
        coords="24,28,190,126"
        href="north-gate.html"
        alt="Read about the north gate"
    >
</map>
~~~

The `<area>` element has no closing tag. Its `shape` and `coords` values set the clickable region. Its `href` makes the region a link.

When an area has an `href`, give it `alt` text. The `alt` text acts as the link's name for people who do not see the image, and for situations where the image cannot load.

## Understand the coordinate system

Coordinates are measured from the top-left corner of the displayed image. The top-left point is `0,0`. The x value grows as you move right, and the y value grows as you move down.

~~~text
0,0 -----------------------> x grows to the right
  |
  |
  v
y grows down
~~~

For example, `24,28` means 24 pixels from the left and 28 pixels from the top. Coordinates are CSS pixels. They describe the displayed image area, so make sure the image and hotspot positions stay aligned when CSS changes its size.

## Choose a shape

The `shape` attribute supports three common shapes:

| Shape | What it describes | Coordinate pattern |
| --- | --- | --- |
| `rect` | A rectangle | Left, top, right, bottom |
| `circle` | A circle | Center x, center y, radius |
| `poly` | A polygon made from straight edges | A sequence of x and y point pairs |

### Make a rectangular region

A rectangle uses two corners. The first pair gives its top-left corner, and the second pair gives its bottom-right corner:

~~~html
<area
    shape="rect"
    coords="24,28,190,126"
    href="north-gate.html"
    alt="Read about the north gate"
>
~~~

The four numbers are `x1,y1,x2,y2`. For a rectangle that extends from x 24 to x 190 and y 28 to y 126, write `coords="24,28,190,126"`.

### Make a circular region

A circle uses its center point and radius:

~~~html
<area
    shape="circle"
    coords="465,112,44"
    href="fountain.html"
    alt="Read about the central fountain"
>
~~~

The values `465,112,44` mean center x 465, center y 112, and radius 44 pixels.

### Make a polygonal region

A polygon uses at least three coordinate pairs to outline its corners:

~~~html
<area
    shape="poly"
    coords="270,188,372,176,430,236,390,316,280,302,244,244"
    href="glasshouse.html"
    alt="Read about the glasshouse"
>
~~~

The pairs are `270,188`, `372,176`, `430,236`, `390,316`, `280,302`, and `244,244`. The browser connects the points in order to make the clickable polygon.

## Build a complete image map

This example assigns one destination to each of three regions on a 600 by 360 pixel garden map:

~~~html
<img
    src="images/northstar-garden-map.png"
    alt="Illustrated map showing the north gate, fountain, and glasshouse"
    usemap="#garden-map"
    width="600"
    height="360"
>

<map name="garden-map">
    <area
        shape="rect"
        coords="24,28,190,126"
        href="north-gate.html"
        alt="Read about the north gate"
    >
    <area
        shape="circle"
        coords="465,112,44"
        href="fountain.html"
        alt="Read about the central fountain"
    >
    <area
        shape="poly"
        coords="270,188,372,176,430,236,390,316,280,302,244,244"
        href="glasshouse.html"
        alt="Read about the glasshouse"
    >
</map>
~~~

The image dimensions and sample coordinates are intended to match a 600 by 360 illustration with those locations in those regions. Coordinates are not guesses about the words in the file name. They must match the visible locations in the actual image.

## Add a regular link list too

The boundaries on an image map are invisible. A visitor may not know where they are, and someone using a keyboard or screen reader may need a clear list of destinations. Add ordinary links with the same destinations:

~~~html
<p>Choose a garden location:</p>
<ul>
    <li><a href="north-gate.html">North gate</a></li>
    <li><a href="fountain.html">Central fountain</a></li>
    <li><a href="glasshouse.html">Glasshouse</a></li>
</ul>
~~~

The map and the list now offer the same choices in different ways. Keep the labels and destinations consistent if either set changes.

## Make a full-image region

The `default` shape describes the whole image and does not use `coords`:

~~~html
<map name="single-destination-map">
    <area
        shape="default"
        href="full-guide.html"
        alt="Open the complete illustrated guide"
    >
</map>
~~~

Use a default area when the entire image has one destination. A full-image region overlaps every other possible region, so do not combine it with hotspots that should lead to different pages.

## Resize carefully

Image map coordinates describe locations in the displayed image. If you change the image's displayed width or height, the hotspots may no longer line up with the visual features. Always test the map at every size where the image is shown.

For example, this CSS scales the image down on a small screen:

~~~css
.garden-map-image {
    display: block;
    max-width: 100%;
    height: auto;
}
~~~

The CSS keeps the image proportional, but you still need to verify that each clickable region aligns with the right feature after resizing. For a beginner page, a fixed-size map with matching coordinates is easier to check. A regular link list remains useful at every size.

## Keep image maps focused on navigation

An image map works when a few clear regions in an image should lead to different pages. Avoid using many tiny or overlapping hotspots. They are difficult to find, describe, and use.

Use a normal link when a visitor should navigate to another page. Use a button for an action on the current page. Keep map link text meaningful, and provide the same destinations as visible links beside the image.

## Common image map problems

| Problem | Why it happens | What to check |
| --- | --- | --- |
| No region responds | The image and map names do not match. | Compare `usemap="#place-map"` with `<map name="place-map">`. |
| A hotspot opens the wrong page | Its `href` points to the wrong destination. | Check the `href` on that specific `<area>`. |
| A hotspot is in the wrong location | Its shape or coordinates do not match the artwork. | Measure from the displayed image's top-left corner. |
| A circle looks misplaced | The first two numbers are not its center or the radius is wrong. | Use center x, center y, radius. |
| A polygon covers the wrong region | The point pairs are in the wrong order or do not outline the feature. | List each vertex in order around the boundary. |
| A hotspot moves away from its feature | CSS resized the image without a matching map layout. | Test the displayed size and adjust the coordinates or layout. |
| A link has no useful accessible name | Its `<area>` is missing clear `alt` text. | Describe the destination in the area's `alt` value. |

## Exercises

### Exercise 1 - Connect a map

Write an image element that connects to a map named `city-map` using `usemap`.

### Exercise 2 - Match the name

The image has `usemap="#museum-map"`. Write the matching opening `map` tag.

### Exercise 3 - Find the mismatch

Why does this image fail to connect to its map? Fix one value.

~~~html
<img src="images/park.png" alt="Park map" usemap="#park-map">
<map name="parks-map"></map>
~~~

### Exercise 4 - Map the rectangle

Write a rectangular area from x 20, y 30 to x 170, y 140. Link it to `pond.html` and describe the destination in its `alt` text.

### Exercise 5 - Read the rectangle coordinates

For `coords="40,25,180,95"`, identify the top-left point and bottom-right point.

### Exercise 6 - Map a circle

Write a circular area with center x 260, center y 120, and radius 35. Link it to `tower.html` and give it descriptive `alt` text.

### Exercise 7 - Read the circle coordinates

In `coords="300,180,24"`, what do the three values represent?

### Exercise 8 - Make a polygon

Write a polygon area with the points `(40,40)`, `(120,30)`, `(150,100)`, and `(60,130)`. Link it to `orchard.html` and describe the link in its `alt` text.

### Exercise 9 - Add an alternative link list

Write an unordered list of ordinary links to `pond.html`, `tower.html`, and `orchard.html`.

### Exercise 10 - Repair an inaccessible area

Add useful alternative text to this area:

~~~html
<area shape="circle" coords="90,90,25" href="library.html">
~~~

### Exercise 11 - Choose an area shape

Choose `rect`, `circle`, or `poly` for each target: a square building, a round fountain, and an irregular island outline.

### Exercise 12 - Find the coordinate origin

Where is the `0,0` point on an image? Which direction does x increase? Which direction does y increase?

### Exercise 13 - Fix a default area

An image has three different destinations, but its map includes one `shape="default"` area. Explain why that can cause a problem and suggest how to fix the map.

### Exercise 14 - Check a resized map

The image is reduced to half its displayed width. What should you test before publishing the page?

### Exercise 15 - Improve a hotspot label

Replace `alt="area 1"` with clear alternative text for a hotspot that links to a page about the east lookout.

## Coding challenge - Build the Windward Isles Visitor Map

Create an original visitor page for a fictional group of islands called **Windward Isles**. Add a map image with hotspots that lead to information pages for different places.

Include:

- A heading and a short introduction to the islands.
- One image connected to a named image map.
- At least three clickable areas that lead to local HTML pages.
- At least two different area shapes, such as a rectangle and a circle.
- Coordinates that match the locations in the image you choose.
- Useful `alt` text on the image and every linked area.
- A visible list of regular links to the same destinations.
- Width and height values that match the image proportions.
- A check that each hotspot stays aligned at the image's displayed size.

Organize your files in a simple structure such as:

~~~text
windward-isles/
|-- index.html
|-- lighthouse.html
|-- harbor.html
|-- garden.html
|-- images/
    |-- island-map.png
~~~

Use an image whose regions are easy to identify. Measure the hotspot boundaries from its top-left corner, then test every area and every regular link in a browser. If you cannot make a region clear and easy to use, keep that destination in the regular link list instead of adding a confusing hotspot.

## Quick self-check

1. Which attribute connects an image to a map?
2. Does the map's `name` value include a leading `#`?
3. Which element describes a clickable shape?
4. What does `alt` describe on a linked area?
5. What four values define a rectangle?
6. What three values define a circle?
7. How are the points in a polygon listed?
8. Where is the coordinate origin?
9. Why is a visible list of regular links helpful?
10. What should you test after resizing an image?

## Summary

- Connect an image map by matching the image's `usemap` value to the map's `name`.
- Use `<area>` elements to define linked regions inside a `<map>`.
- Use `rect`, `circle`, or `poly` for different region shapes.
- Coordinates start at the top-left of the displayed image, with x increasing right and y increasing down.
- Give each linked area clear `alt` text and a real destination.
- Add ordinary links beside the image map so visitors can choose the same destinations another way.
- Test the coordinates whenever the displayed image size changes.

| [Previous: Show Images with Care and Clarity](023-show-images-with-care-and-clarity.md) | [Next: Set Background Images with CSS](025-set-background-images-with-css.md) |
| --- | ---: |

## References

- [Image maps](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/map)
