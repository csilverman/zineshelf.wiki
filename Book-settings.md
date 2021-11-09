# Custom fields

## `nb_dimensions`
_string_
Specifies the aspect ratio of the book.

* `landscape` - Wide pages
* `portrait` - Tall pages
* `horiz-photo` - Fit to landscape photos
* `vert-photo` - Fit to portrait photos

## `nb_stylekit`
Loads a stylesheet containing typographic styling.

* `minipax-hkgrotesk`
* `cutive`

## `nb_type`
Loads the actual typekits for webfonts.

# Typography

## Typekits

Typekits load a set of webfonts. To specify a typekit for a book, add the `nb_type` custom field and add the typekit codes. Currently, they're as follows:

- `besley`
- `cutive-mono`

Note that you can add multiple typekits by delimiting each code with a comma. Do not have a space after the comma.

## Stylekits

Stylekits load type styling.