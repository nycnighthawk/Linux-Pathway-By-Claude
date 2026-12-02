---
{"title": "Using Bake with additional contexts", "url": "https://docs.docker.com/build/bake/contexts/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# syntax=docker/dockerfile:1
FROM alpine
RUN echo "Hello world"
```

docker-bake.hcl

``` {.chroma tabindex="0"}
target "app" {
  contexts = {
    alpine = "docker-image://alpine:3.13"
  }
}
```

## [Using a secondary source directory](#using-a-secondary-source-directory) {#using-a-secondary-source-directory .flex .items-center .gap-2}

Dockerfile

``` {.chroma tabindex="0"}
FROM golang
COPY --from=src . .
```

docker-bake.hcl

``` {.chroma tabindex="0"}
# Running `docker buildx bake app` will result in `src` not pointing
# to some previous build stage but to the client filesystem, not part of the context.
target "app" {
  contexts = {
    src = "../path/to/source"
  }
}
```

## [Using a target as a build context](#using-a-target-as-a-build-context) {#using-a-target-as-a-build-context .flex .items-center .gap-2}

To use a result of one target as a build context of another, specify the target name with `target:` prefix.

baseapp.Dockerfile

``` {.chroma tabindex="0"}
FROM scratch
```

Dockerfile

``` {.chroma tabindex="0"}
# syntax=docker/dockerfile:1
FROM baseapp
RUN echo "Hello world"
```

docker-bake.hcl

``` {.chroma tabindex="0"}
target "base" {
  dockerfile = "baseapp.Dockerfile"
}

target "app" {
  contexts = {
    baseapp = "target:base"
  }
}
```

In most cases you should just use a single multi-stage Dockerfile with multiple targets for similar behavior. This case is only recommended when you have multiple Dockerfiles that can\'t be merged into one.
