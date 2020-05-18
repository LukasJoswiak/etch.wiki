The [sample configuration](https://github.com/LukasJoswiak/etch/blob/master/exampleSite/config.toml) used in the example site is a good starting point. It is reproduced with comments below.

```toml
baseURL = "https://example.com"              # change to the base URL of your website
title = "Website Name"                       # title of your website, used in the nav bar
theme = "etch"
languageCode = "en-US"
enableInlineShortcodes = true
pygmentsCodeFences = true                    # see https://github.com/LukasJoswiak/etch/wiki/Syntax-highlighting
pygmentsUseClasses = true                    # see https://github.com/LukasJoswiak/etch/wiki/Syntax-highlighting

[params]
  description = "Your site description"      # description of your site
  copyright = "Copyright © 2020 Your Name"   # copyright notice displayed at the bottom of each page
  highlight = true                           # see https://github.com/LukasJoswiak/etch/wiki/Syntax-highlighting

[permalinks]
  posts = "/:title/"                         # removes posts/ from blog posts (see below)

[markup.goldmark.renderer]
  unsafe = true                              # allows HTML in Markdown
```

A little more explanation on `posts = "/:title/"`: this updates the URL used to access content added to the `posts` folder. It removes the posts/ prefix, meaning posts can be accessed at *example.com/your-post.md* instead of *example.com/posts/your-post.md*.