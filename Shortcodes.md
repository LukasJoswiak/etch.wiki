Shortcodes are small snippets that can be added inside Markdown files to create predefined output. See the [Hugo documentation on shortcodes](https://gohugo.io/content-management/shortcodes/) for more info.

Etch supports [built-in Hugo shortcodes](https://gohugo.io/content-management/shortcodes/#use-hugos-built-in-shortcodes) and adds additional, custom shortcodes. The table below lists custom shortcodes added to Etch. It also lists built-in shortcodes that have been explicitly tested to ensure compatibility.

| Name          | Type          | Description   | Example       |
| ------------- |---------------| --------------|---------------|
| toc           | custom        | Adds a table of contents. Headings are generated based on header elements in the file. Configurable based on the [table of contents markup configuration](https://gohugo.io/getting-started/configuration-markup/#table-of-contents). | `{{<`&nbsp;`toc`&nbsp;`>}}` |