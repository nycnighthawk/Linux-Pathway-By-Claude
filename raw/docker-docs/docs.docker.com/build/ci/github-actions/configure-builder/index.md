---
{"title": "Configuring your GitHub Actions builder", "url": "https://docs.docker.com/build/ci/github-actions/configure-builder/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# .github/buildkitd.toml
[worker.oci]
  max-parallelism = 4
```

``` {.chroma tabindex="0"}
name: ci

on:
  push:

jobs:
  buildx:
    runs-on: ubuntu-latest
    steps:
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4
        with:
          config: .github/buildkitd.toml
```

## [Append additional nodes to the builder](#append-additional-nodes-to-the-builder) {#append-additional-nodes-to-the-builder .flex .items-center .gap-2}

Buildx supports running builds on multiple machines. This is useful for building [multi-platform images](https://docs.docker.com/build/building/multi-platform/) on native nodes for more complicated cases that aren\'t handled by QEMU. Building on native nodes generally has better performance, and allows you to distribute the build across multiple machines.

You can append nodes to the builder you\'re creating using the `append` option. It takes input in the form of a YAML string document to remove limitations intrinsically linked to GitHub Actions: you can only use strings in the input fields:

  Name                Type     Description
  ------------------- -------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  `name`              String   [Name of the node](/reference/cli/docker/buildx/create/#node) . If empty, it\'s the name of the builder it belongs to, with an index number suffix. This is useful to set it if you want to modify/remove a node in an underlying step of your workflow.
  `endpoint`          String   [Docker context or endpoint](/reference/cli/docker/buildx/create/#description) of the node to add to the builder
  `driver-opts`       List     List of additional [driver-specific options](/reference/cli/docker/buildx/create/#driver-opt)
  `buildkitd-flags`   String   [Flags for buildkitd](/reference/cli/docker/buildx/create/#buildkitd-flags) daemon
  `platforms`         String   Fixed [platforms](/reference/cli/docker/buildx/create/#platform) for the node. If not empty, values take priority over the detected ones.

Here is an example using remote nodes with the [`remote` driver](https://docs.docker.com/build/builders/drivers/remote/) and [TLS authentication](#tls-authentication) :

``` {.chroma tabindex="0"}
name: ci

on:
  push:

jobs:
  buildx:
    runs-on: ubuntu-latest
    steps:
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4
        with:
          driver: remote
          endpoint: tcp://oneprovider:1234
          append: |
            - endpoint: tcp://graviton2:1234
              platforms: linux/arm64
            - endpoint: tcp://linuxone:1234
              platforms: linux/s390x
        env:
          BUILDER_NODE_0_AUTH_TLS_CACERT: ${{ secrets.ONEPROVIDER_CA }}
          BUILDER_NODE_0_AUTH_TLS_CERT: ${{ secrets.ONEPROVIDER_CERT }}
          BUILDER_NODE_0_AUTH_TLS_KEY: ${{ secrets.ONEPROVIDER_KEY }}
          BUILDER_NODE_1_AUTH_TLS_CACERT: ${{ secrets.GRAVITON2_CA }}
          BUILDER_NODE_1_AUTH_TLS_CERT: ${{ secrets.GRAVITON2_CERT }}
          BUILDER_NODE_1_AUTH_TLS_KEY: ${{ secrets.GRAVITON2_KEY }}
          BUILDER_NODE_2_AUTH_TLS_CACERT: ${{ secrets.LINUXONE_CA }}
          BUILDER_NODE_2_AUTH_TLS_CERT: ${{ secrets.LINUXONE_CERT }}
          BUILDER_NODE_2_AUTH_TLS_KEY: ${{ secrets.LINUXONE_KEY }}
```

## [Authentication for remote builders](#authentication-for-remote-builders) {#authentication-for-remote-builders .flex .items-center .gap-2}

The following examples show how to handle authentication for remote builders, using SSH or TLS.

### [SSH authentication](#ssh-authentication) {#ssh-authentication .flex .items-center .gap-2}

To be able to connect to an SSH endpoint using the [`docker-container` driver](https://docs.docker.com/build/builders/drivers/docker-container/) , you have to set up the SSH private key and configuration on the GitHub Runner:

``` {.chroma tabindex="0"}
name: ci

on:
  push:

jobs:
  buildx:
    runs-on: ubuntu-latest
    steps:
      - name: Set up SSH
        uses: MrSquaare/ssh-setup-action@2d028b70b5e397cf8314c6eaea229a6c3e34977a # v3.1.0
        with:
          host: graviton2
          private-key: ${{ secrets.SSH_PRIVATE_KEY }}
          private-key-name: aws_graviton2
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4
        with:
          endpoint: ssh://me@graviton2
```

### [TLS authentication](#tls-authentication) {#tls-authentication .flex .items-center .gap-2}

You can also [set up a remote BuildKit instance](https://docs.docker.com/build/builders/drivers/remote/#example-remote-buildkit-in-docker-container) using the remote driver. To ease the integration in your workflow, you can use an environment variables that sets up authentication using the BuildKit client certificates for the `tcp://`:

-   `BUILDER_NODE_<idx>_AUTH_TLS_CACERT`
-   `BUILDER_NODE_<idx>_AUTH_TLS_CERT`
-   `BUILDER_NODE_<idx>_AUTH_TLS_KEY`

The `<idx>` placeholder is the position of the node in the list of nodes.

``` {.chroma tabindex="0"}
name: ci

on:
  push:

jobs:
  buildx:
    runs-on: ubuntu-latest
    steps:
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4
        with:
          driver: remote
          endpoint: tcp://graviton2:1234
        env:
          BUILDER_NODE_0_AUTH_TLS_CACERT: ${{ secrets.GRAVITON2_CA }}
          BUILDER_NODE_0_AUTH_TLS_CERT: ${{ secrets.GRAVITON2_CERT }}
          BUILDER_NODE_0_AUTH_TLS_KEY: ${{ secrets.GRAVITON2_KEY }}
```

## [Standalone mode](#standalone-mode) {#standalone-mode .flex .items-center .gap-2}

If you don\'t have the Docker CLI installed on the GitHub Runner, the Buildx binary gets invoked directly, instead of calling it as a Docker CLI plugin. This can be useful if you want to use the `kubernetes` driver in your self-hosted runner:

``` {.chroma tabindex="0"}
name: ci

on:
  push:

jobs:
  buildx:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v6
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4
        with:
          driver: kubernetes
      
      - name: Build
        run: |
          buildx build .
```

## [Isolated builders](#isolated-builders) {#isolated-builders .flex .items-center .gap-2}

The following example shows how you can select different builders for different jobs.

An example scenario where this might be useful is when you are using a monorepo, and you want to pinpoint different packages to specific builders. For example, some packages may be particularly resource-intensive to build and require more compute. Or they require a builder equipped with a particular capability or hardware.

For more information about remote builder, see [`remote` driver](https://docs.docker.com/build/builders/drivers/remote/) and the [append builder nodes example](#append-additional-nodes-to-the-builder) .

``` {.chroma tabindex="0"}
name: ci

on:
  push:

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - name: Set up builder1
        uses: docker/setup-buildx-action@v4
        id: builder1
      
      - name: Set up builder2
        uses: docker/setup-buildx-action@v4
        id: builder2
      
      - name: Build against builder1
        uses: docker/build-push-action@v7
        with:
          builder: ${{ steps.builder1.outputs.name }}
          target: mytarget1
      
      - name: Build against builder2
        uses: docker/build-push-action@v7
        with:
          builder: ${{ steps.builder2.outputs.name }}
          target: mytarget2
```
