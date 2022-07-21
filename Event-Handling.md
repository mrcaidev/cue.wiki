`c-on` directive can listen to events on an element. Think of it as a shortcut of `addEventListener`.

```HTML
<!-- index.html -->
<button c-on:click="handler">Greet me</button>
```

```ts
// main.ts
handler() {
  console.log("Hello world");
}
```

```HTML
<!-- Compile result -->
<!-- Will log "Hello world" on click. -->
<button>Greet me</button>
```

Shorthand syntax:

```HTML
<!-- index.html -->
<button @click="handler">Greet me</button>
```