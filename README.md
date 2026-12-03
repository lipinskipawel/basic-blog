# Example Simple blog

Code under this repository is from the yt tutorial and can be found [here](https://www.youtube.com/playlist?list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d).

It is a [React](https://react.dev/) app built with [Vite](https://vite.dev/) and managed with [pnpm](https://pnpm.io/).

## Getting started

Install the dependencies:

```bash
pnpm install
```

### json-server

The blog data is served by json-server from `data/db.json`, and it needs to be running in the background.
Run this command in a separate terminal:

```bash
pnpm api
```

json-server is installed as a dev dependency, so everyone uses the same version.
It serves the API at [http://localhost:8000/blogs](http://localhost:8000/blogs) and saves changes (new or deleted blogs) back into `data/db.json`.

## Available scripts

### `pnpm dev`

Runs the app in development mode.\
Open [http://localhost:5173](http://localhost:5173) to view it in the browser.

The page reloads when you save changes.

### `pnpm api`

Starts json-server on port 8000 with the data from `data/db.json` (see above).

### `pnpm build`

Builds the app for production into the `dist` folder.

### `pnpm preview`

Serves the production build from `dist` locally, so you can check it before deploying.
Run `pnpm build` first.

## Learn more

- [Vite documentation](https://vite.dev/guide/)
- [React documentation](https://react.dev/)
- [pnpm documentation](https://pnpm.io/motivation)
