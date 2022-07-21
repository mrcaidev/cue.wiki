## Build tools

Cue needs the assistance of a certain build tool to function properly, but that knowledge is not required to get you started. In this documentation, we will set up a Cue app with Vite, which is the recommended solution.

[The example in our repo](https://github.com/mrcaidev/cue/tree/master/example) is built upon Vite. You can take a quick look at its code, or [see a live demo](https://stackblitz.com/edit/vitejs-vite-ssa9zh) on StackBlitz.

## Scaffolding

To set up a Cue app with Vite, run the following command:

```
npm create vite@latest # npm
yarn create vite       # yarn
pnpm create vite       # pnpm
```

Whichever one you choose, the output should be the same. In the following steps, we'll use npm as example. Users of other package managers can just replace them with equivalent commands.

Now you should be prompted for a series of questions, which help you scaffold the app:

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

Most files are not needed by our application, so modify the file structure as:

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

Now, a Cue app has been set up. In the next part, we will actually create a Cue app, and see it come into work.

<p align="right">
  <a href="#">Next: Creating an Application 》</a>
</p>