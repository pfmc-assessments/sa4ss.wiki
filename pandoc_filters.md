## [Filters](pandoc.org/lua-filters.html)
When transcribing a document with pandoc, [filters](github.com/pandoc/lua-filters) can be used to change input values to different output values. For example, rmarkdown within R uses filters to insert page breaks and create custom blocks.

An example of how lua filters can be used is provided in the rmarkdown package
```
vignette("lua-filters", package = "rmarkdown")
```
Another example that may be more familiar is the use of `pandoc-citeproc` in the typical command line call to pandoc that facilitates creating references within a document. Converting the reference tags to the appropriate reference notation given their type and location is done using filters. It is just that this process has been highly used and iteratively refined such that there are very few bugs and users are more familiar with the process than for other filters.

### Abstract Syntax Tree (AST)
When converting documents, pandoc creates an abstract syntax tree (AST), which is basically a json structure. For example, a markdown document called ast.md with a single header and a single line of text will have one header and one paragraph in the AST. You can see this structure using JSON output, e.g., `pandoc -f markdown -t json -o ast.json ast.md` and the resulting json file can be read into R using 
```
xfun::tree(jsonlite::fromJSON('ast.json, simplifyVector = FALSE))
```
The AST will be represented as a recursive list. Knowing about the AST will be helpful when trying to use filters because filters modify the AST. Manipulation of the AST is more robust than regex because it manipulates structured data rather than text. For example, regex can pick up a hash tag in a sentence rather than just when they are used to specify a header whereas using structures would only look at headers no matter where the hash symbol occurs in a document. 

Each element of the AST has a label. For example, a table will be labelled as such, "Table". Another common label is "RawBlock" where the structure has two elements, `format` and `content`. Typical formats of a RawBlock include "latex" and "html". To see more details about available structures within the AST see the [AST pandoc documentation](https://metacpan.org/pod/Pandoc::Elements).

Pandoc has built-in functions to manipulate these structures. For example, `is_block` will return TRUE if the structure is a block element.

### Lua
Pandoc uses a scripting language called [lua](lua.org) to filter the latex output. Everything necessary to perform the filtering comes with the installation of pandoc, but more functionality can be utilized if you [have lua on your system](https://www.lua.org/download.html). For example, pandoc provides a sample filter file called sample.lua, the first line of code will produce error messages if your syntax is wrong, where the second line will not show these helpful warnings.
```
lua sample.lua
pandoc -t sample.lua
```
Lua is used within pandoc because it is incredibly fast and it is portable. Lua is distributed in a small package and as an 'out-of-the-box' build that will work on all platforms that have a standard C compiler, even running on mobile devices. More notably, lua can be used within applications and has strong integration with other code languages. 

Within pandoc, filters contain functions written in lua that manipulate portions of the text based on the AST. Thus, each main function is named after an element or label available in the AST. For example, Para is a paragraph and Header is a header. 

Read [this article](http://lua-users.org/lists/lua-l/2007-11/msg00248.html) for more information on why one should use lua.

### Default pandoc filter example
```
pandoc --print-default-data-file sample.lua
```

### Road towards 508 compliance
#### accpdf
I learned about lua filters from [accpdf](https://github.com/klpn/accpdf) while trying to figure out how to make pdf files 508 compliant. I stripped the Julia code out of the example and compiled the `.md` file on my machine. This file was seen as nearly compliant by Stacey Miller and her IT help at the West Coast Regional Office. I then continued down this road of filters and integrated the `.latex` file into the `sadraft.tex` file that serves as the latex template file for all stock assessments built using the sa4ss package. Next, I added the `tagged-filter.lua` and the `makefile` to the skeleton folder so that they would be copied into the stock assessment directory. Some tweaking of the latex code was needed to work with bookdown and existing code. I then added the filter to the call to pandoc by bookdown. This allowed for the removal of the makefile. Though, I think I still need to add the sed call somewhere. At this point, tables were still not compliant.

#### jq
I found a stock overflow question regarding lua filter and Table titled [Using a lua filter, how do you convert a Table into json or native text?](stackoverflow.com/questions/49702708/using-a-lua-filter-how-do-you-convert-a-table-into-json-or-native-text) that was very helpful regarding how to manipulate a RawBlock into something else when you only want specific RawBlocks. This led to also learning sed. 

#### Items that perplex me
 - I cannot get linked text to work with the filter, only with bookdown.
 - Can I use a system call inside of R with the makefile to build compliant documents?