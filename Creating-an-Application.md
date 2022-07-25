## Write HTML

Paste the code below into our `index.html` file.

```HTML
...
<body>
  <div id="app">
    <button :class="status" @click="handleChange">{{ message }}</button>
  </div>
</body>
...
```

This file looks like HTML in every way, except the weird `:` and `@` attribute, and the mysterious `{{}}` in text content. They are called directives and mustache text, which will be further discussed later.

For now, we only need to know that they work as a signal for Cue to replace them with real data. For example, if our script has assigned `"danger"` to variable `status`, Cue will replace `:class="status"` with `class="danger"`. And if our script has assigned `"Hello world"` to variable `message`, `{{ message }}` will be replaced with `Hello world`.

Better still, the HTML will automatically sync with the data, which means the HTML changes whenever the data changes.

## `createApp` API

So now we're going to create that data source for the HTML. This is done by calling `createApp` API.

Paste the code below into our `src/main.ts` file.

```ts
import { createApp } from "@mrcaidev/cue";

createApp({
  root: "#app",
  data: {
    status: "normal",
    message: "hello",
  },
  handleChange() {
    if (this.data.status === "normal") {
      this.data.status = "danger";
      this.data.message = "caution";
    } else {
      this.data.status = "normal";
      this.data.message = "hello";
    }
  },
});
```

### Root Element

The `root` field specifies the root element of our app. All child nodes of this element will be compiled and served by Cue.

It can be any string that `document.querySelector` can receive, like `#app` or `.root`. If the root element is not found, an error will be thrown.

### Data

> If you are familiar with React or Vue, the `data` field is similar to the concept of "states" in React, or "reactive" in Vue.

In `data` field, we can assign values to variables. These variables can find their places in HTML, and keep in sync with it.

In the last section, we have seen examples like `:class="status"`. At compile time, Cue will associate this "status" with the `status` in `data` field, so the element's class name becomes `normal`, rather than the plain text string `status`. Identically, the text content in HTML will no longer be `{{ message }}`, but `hello` instead.

### Methods

Any fields other than `root` and `data` are considered methods. These methods have access to `data` field by `this.data`, thus being able to modify the value of data, trigger side effects with data, etc. In this example, we are toggling the button's status between "normal" and "danger", and showing different messages according to the status.

## Bring It Alive

Now run our app in development mode:

```
npm run dev
```

And you should see a button in the middle of the screen, which can toggle between blue "hello" and red "caution".

This is our first Cue app!

[《 Previous: Quick Start](https://github.com/mrcaidev/cue/wiki/Quick-Start)

[Next: API Documentation 》](https://github.com/mrcaidev/cue/wiki)
