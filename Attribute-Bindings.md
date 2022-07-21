`c-bind` directive can bind an attribute with data. Think of it as mustache text of attributes.

The attribute gets automatically updated if variable value changes.

```HTML
<!-- index.html -->
<p c-bind:id="identity" c-bind:class="category">Hello world</p>
```

```ts
// main.ts
data: {
  identity: "greeting",
  category: "talk",
}
```

```HTML
<!-- Compile result -->
<p id="greeting" class="talk">Hello world</p>
```

Shorthand syntax:

```HTML
<!-- index.html -->
<p :id="identity" :class="category">Hello world</p>
```