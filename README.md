# davidvanvickle.github.io

This project is a Vue-based multiple-choice trivia quiz. It presents 12
questions, records correct and incorrect answers, shows a final score, and
allows the player to try again. The production site is generated in `docs/`
for deployment with GitHub Pages.

## Project setup

Install the pinned dependencies from the lockfile:

```sh
npm ci
```

### Develop locally

Start the Vue development server with hot reload:

```sh
NODE_OPTIONS=--openssl-legacy-provider npm run serve
```

### Build for production

Build the deployable site into `docs/`:

```sh
NODE_OPTIONS=--openssl-legacy-provider npm run build
```

The `NODE_OPTIONS` setting is required when using newer Node.js versions with
the Vue CLI 4/Webpack toolchain.

### Preview the production build

After building, serve the generated `docs/` directory locally:

```sh
python3 -m http.server 4173 --directory docs
```

Then open <http://localhost:4173/>.

### Lint

```sh
npm run lint
```

