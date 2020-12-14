## [Filters](pandoc.org/lua-filters.html)
When transcribing a document with pandoc, [filters](github.com/pandoc/lua-filters) can be used to change input values to different output values. For example, rmarkdown within R uses filters to insert page breaks and create custom blocks.

### Abstract Syntax Tree (AST)
When converting documents, pandoc creates an abstract syntax tree (AST). For example, a markdown document called ast.md with a single header and a single line of text will have one header and one paragraph in the AST. You can see this structure using JSON output, e.g., `pandoc -f markdown -t json -o ast.json ast.md` and the resulting json file can be read into R using 
```
xfun::tree(jsonlite::fromJSON('ast.json, simplifyVector = FALSE))
```
The AST will be represented as a recursive list. Knowing about the AST will be helpful when trying to use filters because the filters can modify the AST. Manipulation of the AST is more robust than regex because it manipulates structured data rather than text, so you know that text that manipulates a structure such as a hash symbol in a sentence will be read as just that, a sentence, rather than a header. 

### Lua
Pandoc comes with [lua](lua.org), a scripting language. But, more functionality can be utilized if you [have lua on your system](https://www.lua.org/download.html). For example, with the sample lua file available through the installation of pandoc called sample.lua, the following code
```
lua sample.lua
```
will produce error messages if your syntax is wrong, where 
```
pandoc -t sample.lua
```
will not show these helpful warnings. 

### Default pandoc filter example
```
pandoc --print-default-data-file sample.lua
```

### LaTex and filters
Filters allow text/code to be changed without having to manually change things.
Filters strip out what is not necessary and add necessary text based on regex of the AST.
Filters can be supplied to Pandoc and will be used at the final stages of compiling to generate a cleaned `.tex` file prior to building a `.pdf. or `.html`.
In particular, the lua filter is very handy and imperative for creating pdf documents that are accessible to those with disabilities.
An example of how lua filters can be used is provided in the rmarkdown package
```
vignette("lua-filters", package = "rmarkdown")
```
Another example that may be more familiar is the use of `pandoc-citeproc` for the creation of references.

I learned about lua filters from [accpdf](https://github.com/klpn/accpdf) while trying to figure out how to make pdf files 508 compliant. I stripped the Julia code out of the example and compiled the `.md` file on my machine. This file was seen as being almost nearly compliant by Stacey Miller and her IT help at the West Coast Regional Office. I then continued down this road of filters and integrated the `.latex` file into the `sadraft.tex` file that serves as the latex template file for all stock assessments built using the sa4ss package. Next, I added the `tagged-filter.lua` and the `makefile` to the skeleton folder so that they would be copied into the stock assessment directory. Some tweaking of the latex code was needed to work with bookdown and existing code.

## Items that perplex me
 - I am still uncertain what the difference is between building the pdf versus pdfnb.
 - I cannot get linked text to work with the filter, only with bookdown.
 - Can I use a system call inside of R with the makefile to build compliant documents?