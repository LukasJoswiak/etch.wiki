Syntax highlighting is performed with [Chroma](https://github.com/alecthomas/chroma) and must be explicitly enabled with a few flags in your site configuration.

``` toml
pygmentsUseClasses = true  # use class names instead of directly inserting color codes
pygmentsCodeFences = true  # enable GitHub style code snippets

[params]
  highlight = true
```

You can now add code snippets in your Markdown.

```html
{{<highlight html>}}
<h1>Hello, World!</h1>
{{</highlight>}}
```

You can also enable GitHub style code snippets with the `pygmentsCodeFences` flag.

```` html
``` html
<h1>Hello, World!</h1>
```
````

### Theme

The default syntax theme is Monokai. To use a different theme, [generate a new stylesheet](https://gohugo.io/content-management/syntax-highlighting/). Run the following commands from the root of your website.

``` bash
$ mkdir -p assets/css/
$ hugo gen chromastyles --style=monokailight > assets/css/syntax.css
```

See the [style gallery](https://xyproto.github.io/splash/docs/) for a list of all available styles.