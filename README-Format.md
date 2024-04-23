A README is a reStructuredText file containing the following elements, in
order.  All top-level elements are separated by one or more blank lines.

- If the README contains any badges (see below), the first paragraph shall be
  the space-separated reStructuredText substitution references for the badges.

- Zero or more paragraphs, each one defining a README *badge* as an inline
  image (i.e., as an `image::` directive in a substitution definition)

- A paragraph of *header links* consisting of one or more hyperlinks in the
  form <code>&#x60;LABEL &lt;URL&gt;&#x60;_</code>.  Each hyperlink is on a
  separate line, and each one after the first is preceded by a vertical bar
  (and optional whitespace) at the beginning of the line.

- An optional `.. contents::` directive with the `:backlinks: top` option
  creating a table of contents

- Zero or more paragraphs of introductory text, terminated by the first section header (see below)

- Zero or more sections of one or more paragraphs each, each beginning with a
  *section header*, a paragraph of two or more lines in which the second line
  contains only equals signs and is the same length as the first
