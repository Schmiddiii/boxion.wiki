# Imports

`use boxion::border;`

# Usage

## Extracting from a layout

After reading the layout section of this wiki you should know how to create a layout. Let `layout` be such a layout made out of sections with identifiers `r1`, `r2` and `r3`.

To convert your layout into usable rects you call `rect::Rect::from_layout_whole`, giving in your layout as a reference. A HashMap of usable rects will be returned with the key being the identifier used when creating the sections.

Therefore you can extract your rects using the following code:

`let hm = rect::Rect::from_layout_whole(&layout);`

`let rect_r1 = &hm["r1"];` 

`let rect_r2 = &hm["r2"];` 

`let rect_r3 = &hm["r3"];` 

## Usage of rects

To write to a rect use the `write` or the `write_trimmed` function of the object. These functions take a mutable reference of where to write, usually `stdout()`, the string to write given as `&str` and the position to write at. These functions will result in an error if the given coordinates are out of bound or if the text cannot be written. 

The difference between `write` and `write_trimmed` ist that when overflowing a line, `write` will insert text in the next line, but `write_trimmed` will shorten the string so it will fit.

You can also write in color using `write_colored_trimmed` or `write_colored`, which will have two additional arguments. These are the foreground- and the background-color used.

You can also clear the contents of the entire rect using the `clear` function, which only takes the argument of the writable output, usually `stdout()`.