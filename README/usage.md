Import the module in the site's configuration:

```yaml
module:
  imports:
    - path: github.com/faetools/module-jquery-sticky
```

Load the scripts at the end of each page, with the partial of [module-js-bundler](https://github.com/faetools/module-js-bundler), which comes with it:

```go-html-template
{{ partial "footer/js" . }}
```

Then say what should stay in view, in a script of the site whose path sorts after `assets/js/jquery-sticky.js`, such as `assets/js/sticky-menu.js`:

```js
$(function () {
	$('.menu').sticky({ topSpacing: 0 });
});
```
