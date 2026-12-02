---
{"title": "Bake targets", "url": "https://docs.docker.com/build/bake/targets/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# Match all targets starting with 'foo-'
$ docker buildx bake "foo-*"

# Match all targets
$ docker buildx bake "*"

# Matches: foo-baz, foo-caz, foo-daz, etc.
$ docker buildx bake "foo-?az"

# Matches: foo-bar, boo-bar
$ docker buildx bake "[fb]oo-bar"

# Matches: mtx-a-b-d, mtx-a-b-e, mtx-a-b-f
$ docker buildx bake "mtx-a-b-*"
```

You can also combine multiple patterns:

``` {.chroma tabindex="0"}
$ docker buildx bake "foo*" "tests"
```

## [Additional resources](#additional-resources) {#additional-resources .flex .items-center .gap-2}

Refer to the following pages to learn more about Bake\'s features:

-   Learn how to use [variables](https://docs.docker.com/build/bake/variables/) in Bake to make your build configuration more flexible.
-   Learn how you can use matrices to build multiple images with different configurations in [Matrices](https://docs.docker.com/build/bake/matrices/) .
-   Head to the [Bake file reference](/build/bake/reference/) to learn about all the properties you can set in a Bake file, and its syntax.
