---
{"title": "Reproducible builds with GitHub Actions", "url": "https://docs.docker.com/build/ci/github-actions/reproducible-builds/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

`SOURCE_DATE_EPOCH` is a [standardized environment variable](https://reproducible-builds.org/docs/source-date-epoch/) for instructing build tools to produce a reproducible output. Setting the environment variable for a build makes the timestamps in the image index, config, and file metadata reflect the specified Unix time.

With Docker GitHub Builder, pass `SOURCE_DATE_EPOCH` as a build argument. With individual actions, use the built-in `env` property on the build step.

## [Unix epoch timestamps](#unix-epoch-timestamps) {#unix-epoch-timestamps .flex .items-center .gap-2}

The following example sets the `SOURCE_DATE_EPOCH` variable to 0, Unix epoch.

### [Set the epoch with GitHub Builder](#set-the-epoch-with-builder) {#set-the-epoch-with-builder .flex .items-center .gap-2}

Pass the fixed epoch through the [Build workflow](https://docs.docker.com/build/ci/github-actions/build-workflow/) :

``` {.chroma tabindex="0"}
name: ci

on:
  push:

jobs:
  build:
    uses: docker/github-builder/.github/workflows/build.yml@v1
    permissions:
      contents: read
      id-token: write
    with:
      output: image
      build-args: |
        SOURCE_DATE_EPOCH=0
      meta-images: user/app
```

For the [Bake workflow](https://docs.docker.com/build/ci/github-actions/bake-workflow/) , set `*.args.SOURCE_DATE_EPOCH=0` using the `set` input.

### [Set the epoch with individual actions](#set-the-epoch-with-individual-actions) {#set-the-epoch-with-individual-actions .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
name: ci

on:
  push:

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Build
        uses: docker/build-push-action@v7
        with:
          tags: user/app:latest
        env:
          SOURCE_DATE_EPOCH: 0
```

``` {.chroma tabindex="0"}
name: ci

on:
  push:

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Build
        uses: docker/bake-action@v7
        env:
          SOURCE_DATE_EPOCH: 0
```

## [Git commit timestamps](#git-commit-timestamps) {#git-commit-timestamps .flex .items-center .gap-2}

The following individual-action examples set `SOURCE_DATE_EPOCH` to the Git commit timestamp. Keep timestamp generation in the caller when it depends on a workflow step. A reusable workflow call cannot reference earlier steps in the same job.

``` {.chroma tabindex="0"}
name: ci

on:
  push:

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Get Git commit timestamps
        run: echo "TIMESTAMP=$(git log -1 --pretty=%ct)" >> $GITHUB_ENV

      - name: Build
        uses: docker/build-push-action@v7
        with:
          tags: user/app:latest
        env:
          SOURCE_DATE_EPOCH: ${{ env.TIMESTAMP }}
```

``` {.chroma tabindex="0"}
name: ci

on:
  push:

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Get Git commit timestamps
        run: echo "TIMESTAMP=$(git log -1 --pretty=%ct)" >> $GITHUB_ENV

      - name: Build
        uses: docker/bake-action@v7
        env:
          SOURCE_DATE_EPOCH: ${{ env.TIMESTAMP }}
```

## [Derive the timestamp from a Git context](#derive-the-timestamp-from-a-git-context) {#derive-the-timestamp-from-a-git-context .flex .items-center .gap-2}

Set `SOURCE_DATE_EPOCH=context` to use the Git context\'s commit timestamp without a separate shell step:

``` {.chroma tabindex="0"}
- name: Build
  uses: docker/build-push-action@v7
  with:
    tags: user/app:latest
    build-args: |
      SOURCE_DATE_EPOCH=context
```

This example uses the action\'s default Git context. For a checked-out repository passed as `context: .`, use an explicit timestamp instead. See [Derive the timestamp from the build context](https://docs.docker.com/build/building/reproducible-builds/#derive-the-timestamp-from-the-build-context) for other context types, or define a [default in the Dockerfile](https://docs.docker.com/build/building/reproducible-builds/#define-a-default-in-the-dockerfile) .

## [Additional information](#additional-information) {#additional-information .flex .items-center .gap-2}

For more information about the `SOURCE_DATE_EPOCH` support in BuildKit, see [BuildKit documentation](https://github.com/moby/buildkit/blob/master/docs/build-repro.md#source_date_epoch) .
