`c-show` directive can bind an element's `style.display` property with data. If that variable's value is falsy, the element won't render on the screen.

The display property gets automatically updated if variable value changes.

> The element still exists in the DOM. It's just not rendered.

```HTML
<!-- index.html -->
<p c-show="shouldShow">Hello world</p>
```

```ts
// main.ts
data: {
  shouldShow: false;
}
```

```HTML
<!-- Compile result -->
<p style="display: none;">Hello world</p>
```