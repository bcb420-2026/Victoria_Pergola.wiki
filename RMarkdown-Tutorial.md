## RMarkdown Key Takeaways

Working through `blank_all_about_me.Rmd` taught me a handful of R Markdown features that are worth remembering for future projects.

### YAML Header Options

These are useful for creating a clean formatting that is easy to follow. `toc: true` and `toc_float: true` give you an auto-generated floating table of contents, and `toc_depth` lets you control how deep it goes. `code_folding: hide` is great for keeping the output clean while still letting readers peek at the code if they want. You can also include a `.bib` file for citations using `bibliography` and `link-citations`.

```
output:
  html_document:
    toc: true                   # this is to generate a table of contents
    toc_depth: 2                # this is to control what level of header we are going to display on the table of contents 
    toc_float: true             #this is to have a floating table of contents
    code_folding: hide          # this is to fold/hide the code 
bibliography: references.bib    # this is for the citations/bibliography 
link-citations: true            # this is for the citations/bibliography 
```

### Chunk Options 

Inside the setup chunk, `knitr::opts_chunk$set()` lets you set global defaults for all code chunks at once — things like `echo = FALSE` to hide code, `warning = FALSE` to suppress warnings, and `knitr.kable.max_rows` to cap table rows. Individual chunks can then override these with their own options like `include`, `echo`, and `fig.cap` for figure captions.

### Custom Anchor IDs

You can define custom anchor IDs on section headers using the `{#my-id}` syntax. This is handy for linking to specific sections within the document, like building a Q&A section at the bottom that jumps to the relevant answers.

### Inline Images with Width Control

Images can be embedded with `![](image.png){width="30%"}` to control their display size directly in the markdown. Useful for laying out multiple images side by side.