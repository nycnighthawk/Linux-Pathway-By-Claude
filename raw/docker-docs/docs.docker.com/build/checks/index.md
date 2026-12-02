---
{"title": "Checking your build configuration", "url": "https://docs.docker.com/build/checks/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# syntax=docker/dockerfile:1
# check=skip=JSONArgsRecommended,StageNameCasing

FROM alpine AS BASE_STAGE
CMD echo "Hello, world!"
```

Building this Dockerfile results in no check violations.

You can also skip checks by passing the `BUILDKIT_DOCKERFILE_CHECK` build argument with a CSV string of check IDs you want to skip. For example:

``` {.chroma tabindex="0"}
$ docker build --check --build-arg "BUILDKIT_DOCKERFILE_CHECK=skip=JSONArgsRecommended,StageNameCasing" .
```

To skip all checks, use the `skip=all` parameter:

Dockerfile

``` {.chroma tabindex="0"}
# syntax=docker/dockerfile:1
# check=skip=all
```

## [Combine error and skip parameters for check directives](#combine-error-and-skip-parameters-for-check-directives) {#combine-error-and-skip-parameters-for-check-directives .flex .items-center .gap-2}

To both skip specific checks and error on check violations, pass both the `skip` and `error` parameters separated by a semi-colon (`;`) to the `check` directive in your Dockerfile or in a build argument. For example:

Dockerfile

``` {.chroma tabindex="0"}
# syntax=docker/dockerfile:1
# check=skip=JSONArgsRecommended,StageNameCasing;error=true
```

Build argument

``` {.chroma tabindex="0"}
$ docker build --check --build-arg "BUILDKIT_DOCKERFILE_CHECK=skip=JSONArgsRecommended,StageNameCasing;error=true" .
```

## [Experimental checks](#experimental-checks) {#experimental-checks .flex .items-center .gap-2}

Before checks are promoted to stable, they may be available as experimental checks. Experimental checks are disabled by default. To see the list of experimental checks available, refer to the [Build checks reference](/reference/build-checks/) .

To enable all experimental checks, set the `BUILDKIT_DOCKERFILE_CHECK` build argument to `experimental=all`:

``` {.chroma tabindex="0"}
$ docker build --check --build-arg "BUILDKIT_DOCKERFILE_CHECK=experimental=all" .
```

You can also enable experimental checks in your Dockerfile using the `check` directive:

Dockerfile

``` {.chroma tabindex="0"}
# syntax=docker/dockerfile:1
# check=experimental=all
```

To selectively enable experimental checks, you can pass a CSV string of the check IDs you want to enable, either to the `check` directive in your Dockerfile or as a build argument. For example:

Dockerfile

``` {.chroma tabindex="0"}
# syntax=docker/dockerfile:1
# check=experimental=JSONArgsRecommended,StageNameCasing
```

Note that the `experimental` directive takes precedence over the `skip` directive, meaning that experimental checks will run regardless of the `skip` directive you have set. For example, if you set `skip=all` and enable experimental checks, the experimental checks will still run:

Dockerfile

``` {.chroma tabindex="0"}
# syntax=docker/dockerfile:1
# check=skip=all;experimental=all
```

## [Further reading](#further-reading) {#further-reading .flex .items-center .gap-2}

For more information about using build checks, see:

-   [Build checks reference](/reference/build-checks/)
-   [Validating build configuration with GitHub Actions](https://docs.docker.com/build/ci/github-actions/checks/)
