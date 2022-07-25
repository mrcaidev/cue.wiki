## Build tools

Cue needs the assistance of build tools to function properly, but that knowledge is not required to get you started. In this documentation, we will set up a Cue app with Vite, which is the recommended solution.

[The example in our repo](https://github.com/mrcaidev/cue/tree/master/example) is built upon Vite. You can take a quick look at its code, or [see a live demo](https://stackblitz.com/edit/vitejs-vite-d8bl4y) on StackBlitz.

## Scaffolding

To set up a Cue app with Vite, run the following command:

```
npm create vite@latest # npm
yarn create vite       # yarn
pnpm create vite       # pnpm
```

Whichever one you choose, the output should be the same. In the following steps, we'll use npm as example. Users of other package managers can just replace them with equivalent commands.

Now you should be prompted for a series of questions, which will help you scaffold the app:

```
? Project name: cue-example
? Select a framework: vanilla
? Select a variant: vanilla-ts    # vanilla (js) is certainly supported.
```

## Cue Installation

Open the directory with your favourite code editor. Run the following command to install `@mrcaidev/cue`:

```
npm i @mrcaidev/cue
```

These files below are all we need for a Cue app, so you can safely remove all other.

```
cue-example
├── src
│   ├── main.ts          # This is where our app resides. Leave it empty now.
│   └── vite-env.d.ts
├── favicon.svg
├── index.html           # This is the HTML our app depends on. Leave it empty now.
├── package-lock.json
├── package.json
└── tsconfig.json
```

## App Structure

Basically, Cue is composed of HTML, CSS and JS. (Sound pretty primitive!)

### HTML

Different from [React's JSX syntax](https://reactjs.org/docs/introducing-jsx.html), or [Vue's SFC syntax](https://vuejs.org/guide/introduction.html#single-file-components), Cue uses vanilla HTML, just like the time before React.

In HTML, however, some additional features are made possible by Cue, like template syntax and directives, which will be covered soon after.

### CSS

Cue has nothing to do with styling, nor does it care about what kind of CSS you write. Sass, Less, Tailwind... You can choose whichever you like, as long as it's supported by the build tool (here Vite) - or bundling tool, specifically speaking.

However, this also means you have to deal with the loader yourself. Cue will not handle it automatically for you.

### JS

JavaScript (or TypeScript) files are where the real magic happens. Here we will use `createApp` API to breathe life into HTML, which we'll see in the next part.

[《 Previous: Back to Homepage](https://github.com/mrcaidev/cue/wiki)

[Next: Creating an Application 》](https://github.com/mrcaidev/cue/wiki/Creating-an-Application)
