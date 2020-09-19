# Imports

`use boxion::border;`

# Usage

As already mentioned in the layouts section of this wiki, borders can be used to show the area of the sections.

## Pre-defined borders

A few borders are already defined in `boxion::borders`. These are `LINED`, which will show a continuous line around the section, and `SPACE` which will just leave empty space around the section.

## Defining borders

To define borders just create a new object of type `Border` from `boxion::border`. Every border has the attribute `n`, `s`, `e`, `w`, `ne`, `nw`, `se` and `sw` of type char that represent the character to be placed on the respective border of the section.