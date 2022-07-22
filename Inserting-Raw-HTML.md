`c-html` directive can insert raw HTML into a container node.

This may be helpful when integrating with third-party libraries, e.g. render HTML generated from markdown.

```HTML
<!-- index.html -->
<div c-html="rawHtml" />
```

```ts
// main.ts
data: {
  rawHtml: "<p>Hello world</p>"
}
```

```HTML
<!-- Compile result -->
<div>
  <p>Hello world</p>
</div>
```