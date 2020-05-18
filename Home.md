# Installation

To install `etch`, clone the repository into the `themes` folder in the root of your site.

```
$ git clone git@github.com:LukasJoswiak/etch.git themes/etch
```

Then, use the theme to generate your site.

```
$ hugo server -t etch
```

# Writing

Writing should go in `content/posts`. This is important, as the theme looks in this folder for posts to display on the homepage. Create a new post with the command:

```bash
hugo new posts/my-post.md
```

# Supporting Pages

Single use pages should be added to folders inside of content. For example, to create an *About* page, run:

```bash
hugo new about/index.md
```

Content not in `content/posts` will show in the navigation bar up top.