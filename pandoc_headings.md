## Pandoc headings
All heading should have a new line before them. Otherwise, headings could be missed because a line of text could in theory start with a hash. The use of the new line makes it clear between what is a heading and what is just a line of text.

Headers have attributes assigned to them, which pandoc does for you. Headings with the class `unnumbered` will not be numbered, where a single hyphen is equivalent to `.unnumbered` and preferable in non-English documents, and thus, should always be used. 
Labels are also used within headings to reference the header later in the text. For example, `# my heading {#foo}` will assign the label foo to my heading. Reference links are case-insensitive. Explicit link references always take priority over implicit heading references. The following are all equivalent for a labelled header, though only the latter two explicitly define the label, the first two have inferred labels:
```
# heading in html
# [heading in html]
# [heading in html][heading-in-html]
# [heading in html][#heading-in-html]
```
The following example shows how to use linked references to override the header reference.
```
# foo
See [foo]

[foo]: bar
```
Headers actually have a complex structure that is often not fully utilized.
```
{#identifier .class .class key=value key=value}
```