---
{"title": "Use Compose Watch", "url": "https://docs.docker.com/compose/how-tos/file-watch/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# Run as a non-privileged user
FROM node:18
RUN useradd -ms /bin/sh -u 1001 app
USER app

# Install dependencies
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install

# Copy source files into application directory
COPY --chown=app:app . /app
```

### [`action`](#action) {#action .flex .items-center .gap-2}

#### [Sync](#sync) {#sync .flex .items-center .gap-2}

If `action` is set to `sync`, Compose makes sure any changes made to files on your host automatically match with the corresponding files within the service container.

`sync` is ideal for frameworks that support \"Hot Reload\" or equivalent functionality.

More generally, `sync` rules can be used in place of bind mounts for many development use cases.

#### [Rebuild](#rebuild) {#rebuild .flex .items-center .gap-2}

If `action` is set to `rebuild`, Compose automatically builds a new image with BuildKit and replaces the running service container.

The behavior is the same as running `docker compose up --build <svc>`.

Rebuild is ideal for compiled languages or as a fallback for modifications to particular files that require a full image rebuild (e.g. `package.json`).

> Note
>
> When a service is rebuilt, the previous image version becomes dangling. By default, Compose removes these superseded dangling images after each rebuild to avoid accumulating unused layers. To keep them, use `docker compose watch --prune=false`.

#### [Sync + Restart](#sync--restart) {#sync--restart .flex .items-center .gap-2}

If `action` is set to `sync+restart`, Compose synchronizes your changes with the service containers and restarts them.

`sync+restart` is ideal when the config file changes, and you don\'t need to rebuild the image but just restart the main process of the service containers. It will work well when you update a database configuration or your `nginx.conf` file, for example.

> Tip
>
> Optimize your `Dockerfile` for speedy incremental rebuilds with [image layer caching](/build/cache) and [multi-stage builds](/build/building/multi-stage/) .

### [`path` and `target`](#path-and-target) {#path-and-target .flex .items-center .gap-2}

The `target` field controls how the path is mapped into the container.

For `path: ./app/html` and a change to `./app/html/index.html`:

-   `target: /app/html` -\> `/app/html/index.html`
-   `target: /app/static` -\> `/app/static/index.html`
-   `target: /assets` -\> `/assets/index.html`

### [`ignore`](#ignore) {#ignore .flex .items-center .gap-2}

The `ignore` patterns are relative to the `path` defined in the current `watch` action, not to the project directory. In the following Example 1, the ignore path would be relative to the `./web` directory specified in the `path` attribute.

### [`initial_sync`](#initial_sync) {#initial_sync .flex .items-center .gap-2}

When using a `sync+x` action, the `initial_sync` attribute tells Compose to ensure files that are part of the defined `path` are up to date before starting a new watch session.

## [Example 1](#example-1) {#example-1 .flex .items-center .gap-2}

This minimal example targets a Node.js application with the following structure:

``` {.chroma tabindex="0"}
myproject/
├── web/
│   ├── App.jsx
│   ├── index.js
│   └── node_modules/
├── Dockerfile
├── compose.yaml
└── package.json
```

``` {.chroma tabindex="0"}
services:
  web:
    build: .
    command: npm start
    develop:
      watch:
        - action: sync
          path: ./web
          target: /src/web
          initial_sync: true
          ignore:
            - node_modules/
        - action: rebuild
          path: package.json
```

In this example, when running `docker compose up --watch`, a container for the `web` service is launched using an image built from the `Dockerfile` in the project\'s root. The `web` service runs `npm start` for its command, which then launches a development version of the application with Hot Module Reload enabled in the bundler (Webpack, Vite, Turbopack, etc).

After the service is up, the watch mode starts monitoring the target directories and files. Then, whenever a source file in the `web/` directory is changed, Compose syncs the file to the corresponding location under `/src/web` inside the container. For example, `./web/App.jsx` is copied to `/src/web/App.jsx`.

Once copied, the bundler updates the running application without a restart.

And in this case, the `ignore` rule would apply to `myproject/web/node_modules/`, not `myproject/node_modules/`.

Unlike source code files, adding a new dependency can't be done on-the-fly, so whenever `package.json` is changed, Compose rebuilds the image and recreates the `web` service container.

This pattern can be followed for many languages and frameworks, such as Python with Flask: Python source files can be synced while a change to `requirements.txt` should trigger a rebuild.

## [Example 2](#example-2) {#example-2 .flex .items-center .gap-2}

Adapting the previous example to demonstrate `sync+restart`:

``` {.chroma tabindex="0"}
services:
  web:
    build: .
    command: npm start
    develop:
      watch:
        - action: sync
          path: ./web
          target: /app/web
          ignore:
            - node_modules/
        - action: sync+restart
          path: ./proxy/nginx.conf
          target: /etc/nginx/conf.d/default.conf

  backend:
    build:
      context: backend
      target: builder
```

This setup demonstrates how to use the `sync+restart` action in Docker Compose to efficiently develop and test a Node.js application with a frontend web server and backend service. The configuration ensures that changes to the application code and configuration files are quickly synchronized and applied, with the `web` service restarting as needed to reflect the changes.

## [Use `watch`](#use-watch) {#use-watch .flex .items-center .gap-2}

1.  Add `watch` sections to one or more services in `compose.yaml`.
2.  Run `docker compose up --watch` to build and launch a Compose project and start the file watch mode.
3.  Edit service source files using your preferred IDE or editor.

> Note
>
> Watch can also be used with the dedicated `docker compose watch` command if you don\'t want to get the application logs mixed with the (re)build logs and filesystem sync events.

> Tip
>
> Check out [`dockersamples/avatars`](https://github.com/dockersamples/avatars) , or [local setup for Docker docs](https://github.com/docker/docs/blob/main/CONTRIBUTING.md) for a demonstration of Compose `watch`.

## [Reference](#reference) {#reference .flex .items-center .gap-2}

-   [Compose Develop Specification](https://docs.docker.com/reference/compose-file/develop/)
