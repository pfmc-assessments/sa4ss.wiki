### 508 compliance
The road towards compliance was not linear and I believe that part of the process is in learning about the failed attempts as well as the successful events. Thus, these notes include unproductive content as well as productive information that should be used going forward.

Table of contents
- [accpdf](#accpdf)
- [jq](#jq)
- [Unsolved mysteries](#unsolved-mysteries)

#### accpdf
I learned about lua filters from [accpdf](https://github.com/klpn/accpdf) while trying to figure out how to make pdf files 508 compliant. I stripped the Julia code out of the example and compiled the `.md` file on my machine. This file was seen as nearly compliant by Stacey Miller and her IT help at the West Coast Regional Office. I then continued down this road of filters and integrated the `.latex` file into the `sadraft.tex` file that serves as the latex template file for all stock assessments built using the sa4ss package. Next, I added the `tagged-filter.lua` and the `makefile` to the skeleton folder so that they would be copied into the stock assessment directory. Some tweaking of the latex code was needed to work with bookdown and existing code. I then added the filter to the call to pandoc by bookdown. This allowed for the removal of the makefile. Though, I think I still need to add the sed call somewhere. At this point, tables were still not compliant.

#### jq
I found a stock overflow question regarding lua filter and Table titled [Using a lua filter, how do you convert a Table into json or native text?](stackoverflow.com/questions/49702708/using-a-lua-filter-how-do-you-convert-a-table-into-json-or-native-text) that was very helpful regarding how to manipulate a RawBlock into something else when you only want specific RawBlocks. This led to also learning sed. 

#### Unsolved mysteries
 - I cannot get linked text to work with the filter, only with bookdown.
 - Can I use a system call inside of R with the makefile to build compliant documents?