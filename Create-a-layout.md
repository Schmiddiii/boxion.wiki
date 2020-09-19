
# Imports

## Neccessary imports

`use boxion::layout;`

## Optional import

`use boxion::border;`

This import is neccessary if you want borders around your sections.

# Usage

## Creating the sections

Every section needs to have an identifier. This must be of type `&str` or `String`. To initialize a section you need to call one of the static `new` functions provided in `layout::Layout`. If you use the identifier `String` you just have to use the `new` function provided.
If you want to use `&str` you have to call `new_str`. Both of these functions take the respective identifier.

If you want your section to have borders you have to call `new_border` or `new_border_str`, which are similar to the above mentioned functions but take one more argument, the border. Please refer to the border section of the wiki to learn more, for now we will just use the 
`border::LINED` border provided by `boxion::border`.

Therefore you can initialize your section using one of the following: 

`let r1 = layout::Layout::new(String::from("r1"));`

`let r2 = layout::Layout::new_str("r2");`

`let r3 = layout::Layout::new_border(String::from("r3"), border::LINED);`

`let r4 = layout::Layout::new_border_str("r4", border::LINED);`

## Merging your sections

Merging two sections can be done in two ways. 
The first way is using percentages. Using percentages will set the width/height of the first section to the percentage amount of the whole section. This is done by calling `layout::Layout::merge`. This function takes for values.
The first two are the sections to be merged. The first section will always be on the left/top of the other section. The next argument is the direction of the merge and can either be `layout::SplitDirection::HORIZONTAL`, which will place the sections next to each other, and `layout::SplitDirection::VERTICAL`, which will place the sections on top of each other. The last argument is the percentage as a floating value between 0 and 1.

You can also merge using a specified width/height of one of the sections. This is done by using `layout::Layout::merge_value`.
It also takes four arguments, the first three are equivalent to `layout::Layout::merge`, the last is an integer. If the last argument is positive the first section will get the specified width/height of the argument, otherwise the second section will get the specified width/height.

Both methods return another layout, which can therefor be merged with other layouts.

`let r4 = layout::Layout::merge(r1, r2, layout::SplitDirection::HORIZONTAL, 0.5);`

`let r5 = layout::Layout::merge_value(r3, r4, layout::SplitDirection::VERTICAL, 10);`

`let r6 = layout::Layout::merge(r4, r5, layout::SplitDirection::HORIZONTAL, 0.3);`