A changelog is a Markdown or reStructuredText file containing an intro and one
or more sections, each one corresponding to a different version/release.

- Each section begins with a line of the form `VERSION (DATE)` followed by a
  line consisting of three or more hyphens.
    - Dates should be in `YYYY-MM-DD` format
    - For the currently in-development version, the date should read "`in
      development`"

- The remainder of each section after the starting lines is freeform.

- Sections should be separated by blank lines.

- The intro is all text before the first section.  It may contain other
  sectional headings (albeit ones not made with hyphens).
