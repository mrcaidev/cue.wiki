**Mustache syntax** (`{{}}`) distinguishes variable strings from normal plain strings.

When Cue meets mustache syntax in HTML, it will attempt to find the corresponding variable in `data` field specified in script file. If found, it will replace the whole mustache text with the value of the variable. Otherwise, the text fallbacks to "".

The text content gets automatically updated if variable value changes.

```HTML
<!-- index.html -->
<p>{{ message }}</p>
```

```ts
// main.ts
data: {
  message: "Hello world",
}
```

```HTML
<!-- Compile result -->
<p>Hello world</p>
```