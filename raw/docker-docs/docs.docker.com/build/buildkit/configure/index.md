---
{"title": "Configure BuildKit", "url": "https://docs.docker.com/build/buildkit/configure/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# syntax=docker/dockerfile:1

ARG BUILDKIT_VERSION=v0.32.0
ARG CNI_VERSION=v1.0.1

FROM --platform=$BUILDPLATFORM alpine AS cni-plugins
RUN apk add --no-cache curl
ARG CNI_VERSION
ARG TARGETOS
ARG TARGETARCH
WORKDIR /opt/cni/bin
RUN curl -Ls https://github.com/containernetworking/plugins/releases/download/$CNI_VERSION/cni-plugins-$TARGETOS-$TARGETARCH-$CNI_VERSION.tgz | tar xzv

FROM moby/buildkit:${BUILDKIT_VERSION}
ARG BUILDKIT_VERSION
RUN apk add --no-cache iptables
COPY --from=cni-plugins /opt/cni/bin /opt/cni/bin
ADD https://raw.githubusercontent.com/moby/buildkit/${BUILDKIT_VERSION}/hack/fixtures/cni.json /etc/buildkit/cni.json
```

Now you can build this image, and create a builder instance from it using [the `--driver-opt image` option](/reference/cli/docker/buildx/create/#driver-opt) :

``` {.chroma tabindex="0"}
$ docker buildx build --tag buildkit-cni:local --load .
$ docker buildx create --use --bootstrap \
  --name mybuilder \
  --driver docker-container \
  --driver-opt "image=buildkit-cni:local" \
  --buildkitd-flags "--oci-worker-net=cni"
```

## [Proxy networking](#proxy-networking) {#proxy-networking .flex .items-center .gap-2}

You can route Linux build steps through a BuildKit-managed HTTP(S) proxy. The proxy can check requests against source policies and record downloaded dependencies in provenance attestations. `RUN --network=none` remains offline.

For setup instructions, application requirements, and an example policy, see [Block URLs in build steps](https://docs.docker.com/build/policies/usage/#block-urls-in-build-steps) .

## [Resource limiting](#resource-limiting) {#resource-limiting .flex .items-center .gap-2}

### [Max parallelism](#max-parallelism) {#max-parallelism .flex .items-center .gap-2}

You can limit the parallelism of the BuildKit solver, which is particularly useful for low-powered machines, using a [BuildKit configuration](https://docs.docker.com/build/buildkit/toml-configuration/) while creating a builder with the [`--buildkitd-config` flag](/reference/cli/docker/buildx/create/#buildkitd-config) .

``` {.chroma tabindex="0"}
# /etc/buildkitd.toml
[worker.oci]
  max-parallelism = 4
```

Now you can [create a `docker-container` builder](https://docs.docker.com/build/builders/drivers/docker-container/) that will use this BuildKit configuration to limit parallelism.

``` {.chroma tabindex="0"}
$ docker buildx create --use \
  --name mybuilder \
  --driver docker-container \
  --buildkitd-config /etc/buildkitd.toml
```

### [TCP connection limit](#tcp-connection-limit) {#tcp-connection-limit .flex .items-center .gap-2}

TCP connections are limited to 4 simultaneous connections per registry for pulling and pushing images, plus one additional connection dedicated to metadata requests. This connection limit prevents your build from getting stuck while pulling images. The dedicated metadata connection helps reduce the overall build time.

More information: [moby/buildkit#2259](https://github.com/moby/buildkit/pull/2259)
