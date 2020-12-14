## Pandoc templates

Pandoc uses templates to translate documents by pulling information from templates to add things such as headers and footers. Think about all of the text that comes before \begin{document} in a native .tex file if you are building a pdf from a single file without a style guide. There is typically a lot of text here that is absent from a native .md file. Pandoc basically adds all of this header information for you. To see what is added by default, navigate to the command line and type
```
pandoc -D latex
```
where -D is to show the template for the type of format that the user specifies, here it was latex. Other options include html and opendocument. You can save this information to a file named pandoclatextamplate.tex by calling the following command from the command line:
```
pandoc -D latex >> pandoclatextemplate.tex
```
### Variables
Pandoc templates use variables to set information. These variables can be present in the style files, YAML headers, or set using `pandoc -V/--variable`. 

Users can write their own custom templates that set and manipulate these variables, but be aware that pandoc is constantly changing, and thus, your custom template might also need to change. Therefore, the most sustainable development path going forward would be to fork and clone the [repository that stores the code for pandoc](https://github.com/jgm/pandoc) and implement your changes to the forked version of the default template. Then, one could add changes, commit them, and rebase from the upstream master branch. This workflow ensures that your template is always compatible with the current template.

### Syntax

#### Comments
```
$-- to the end of the line will be a comment
```

#### Delimiters
```
$foo$
$foo.bar.baz$
$foo$
```
where the variable name, here foo, must start with a letter but it can contain letters, numbers, underscores, hyphens, or full stops. Full stops are used to create structure, e.g., foo.foolish will return foolish, which is a field of foo.

#### Conditionals
Conditionals begin with `if(variable)` and end with `endif` with optional `else` statements inside the conditional. If statements are used when the variable has a non-empty value, otherwise the else statement will be evaluated. `elseif` can be used to simplify nested conditionals, though I don't quite understand them yet.
```
$if(foo)$
part one
$else$
part two
$endif$
```

#### For statements
Loops begin with `for(variable)` and end with `endifor`. If the variable is an array, then the material inside the loop will be evaluated repeatedly and variable will be set to each value of the array in turn and concatenated. If variable is a map, then the material inside will be set to the map. The variable `it` can be used instead of the variable name inside the for loop.

#### Metadata
Typically, users don't need to access metadata and are instead more concerned about text that is actually rendered in the document. Regardless, pandoc sets metadata behind the scenes. For example, `title-meta` is set based on the `title` entry in either the latex file or the yaml header in a markdown file. This is also how author and the language (`lang: en-GB`) is set.

There is a length list of variables that are specific to beamer slides, for example `aspectratio` sets the slide aspect ratio to 43 by default, which results in 4:3. Lots of the other options pertain to the theme, but see the [pandoc documentation](pandoc.org/MANUAL.html#tempaltes) for further information.

There is a length list of variables that are specific to creating a pdf. These variables are specific to the engine used, but are similar across engines. For example, `natbiboptions` lists the options for `natbib`.