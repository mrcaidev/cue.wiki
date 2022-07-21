`c-model` directive imposes a two-way binding between element and data. Think of it as a combination of `c-bind` and `c-on`.

When we are saying "two-way binding", we mean that: The event triggered on element will result in a change on data, and the change on data will be reflected on element.

This directive only works for form elements, including:

- `<input type="text">`
- `<input type="checkbox">` (Single or multiple)
- `<input type="radio">`
- `<textarea>`
- `<select>`

```HTML
<!-- index.html -->
<input type="text" c-model="message" />
```

```ts
// main.ts
data: {
  message: "",
}
```

```HTML
<!-- Compile result -->
<input type="text" />
```

For more examples, see [this demo](https://stackblitz.com/edit/vitejs-vite-ssa9zh?file=index.html).