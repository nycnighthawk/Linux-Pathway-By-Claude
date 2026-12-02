---
{"title": "Docker container driver", "url": "https://docs.docker.com/build/builders/drivers/docker-container/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# setup a builder
$ docker buildx create --name=container --driver=docker-container --use --bootstrap
container
$ docker buildx ls
NAME/NODE       DRIVER/ENDPOINT              STATUS   BUILDKIT PLATFORMS
container *     docker-container
  container0    desktop-linux                running  v0.10.5  linux/amd64
$ docker volume ls
DRIVER    VOLUME NAME
local     buildx_buildkit_container0_state

# remove the builder while persisting state
$ docker buildx rm --keep-state container
$ docker volume ls
DRIVER    VOLUME NAME
local     buildx_buildkit_container0_state

# the newly created driver with the same name will have all the state of the previous one!
$ docker buildx create --name=container --driver=docker-container --use --bootstrap
container
```

## [QEMU](#qemu) {#qemu .flex .items-center .gap-2}

The `docker-container` driver supports using [QEMU](https://www.qemu.org/) (user mode) to build non-native platforms. Use the `--platform` flag to specify which architectures that you want to build for.

For example, to build a Linux image for `amd64` and `arm64`:

``` {.chroma tabindex="0"}
$ docker buildx build \
  --builder=container \
  --platform=linux/amd64,linux/arm64 \
  -t <registry>/<image> \
  --push .
```

> Note
>
> Emulation with QEMU can be much slower than native builds, especially for compute-heavy tasks like compilation and compression or decompression.

## [Custom network](#custom-network) {#custom-network .flex .items-center .gap-2}

You can customize the network that the builder container uses. This is useful if you need to use a specific network for your builds.

For example, let\'s [create a network](/reference/cli/docker/network/create/) named `foonet`:

``` {.chroma tabindex="0"}
$ docker network create foonet
```

Now create a [`docker-container` builder](/reference/cli/docker/buildx/create/) that will use this network:

``` {.chroma tabindex="0"}
$ docker buildx create --use \
  --name mybuilder \
  --driver docker-container \
  --driver-opt "network=foonet"
```

Boot and [inspect `mybuilder`](/reference/cli/docker/buildx/inspect/) :

``` {.chroma tabindex="0"}
$ docker buildx inspect --bootstrap
```

[Inspect the builder container](/reference/cli/docker/inspect/) and see what network is being used:

``` {.chroma tabindex="0"}
$ docker inspect buildx_buildkit_mybuilder0 --format={{.NetworkSettings.Networks}}
map[foonet:0xc00018c0c0]
```

## [Further reading](#further-reading) {#further-reading .flex .items-center .gap-2}

For more information on the Docker container driver, see the [buildx reference](/reference/cli/docker/buildx/create/#driver) .
