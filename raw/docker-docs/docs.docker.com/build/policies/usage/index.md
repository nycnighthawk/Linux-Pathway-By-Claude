---
{"title": "Using build policies", "url": "https://docs.docker.com/build/policies/usage/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# HTTP downloads
$ docker buildx policy eval --print https://releases.hashicorp.com/terraform/1.5.0/terraform.zip

# Images (requires docker-image:// prefix)
$ docker buildx policy eval --print docker-image://alpine:3.19

# Local context
$ docker buildx policy eval --print .
```

Shows information parsed from the source without fetching. Use `--fields` to fetch specific metadata (see [above](#testing-policies-with-policy-eval) ).

#### [Test with specific policy files](#test-with-specific-policy-files) {#test-with-specific-policy-files .flex .items-center .gap-2}

The `--file` flag (`-f`) specifies which policy file to load by providing the base Dockerfile name (without the `.rego` extension). This is useful for testing sources against policies associated with different Dockerfiles.

For example, to test a source against the policy for `app.Dockerfile`:

``` {.chroma tabindex="0"}
$ docker buildx policy eval --file app.Dockerfile .
```

This loads `app.Dockerfile.rego` and tests whether it allows the source `.` (the local directory). The flag defaults to `Dockerfile` if not specified.

Test different sources against your policy:

``` {.chroma tabindex="0"}
$ docker buildx policy eval --file app.Dockerfile \
    https://github.com/org/repo.git
$ docker buildx policy eval --file app.Dockerfile docker-image://alpine:3.19
```

To read the policy from standard input instead, use `--file -`. Buildx reads the policy directly, without appending `.rego` to the filename:

``` {.chroma tabindex="0"}
$ cat app.Dockerfile.rego | docker buildx policy eval --file - \
    docker-image://alpine:3.19
```

#### [Evaluate a specific platform](#evaluate-a-specific-platform) {#evaluate-a-specific-platform .flex .items-center .gap-2}

Use `--platform` to choose the platform whose image metadata the policy evaluates. Without it, Buildx uses the first platform of the builder\'s first worker.

``` {.chroma tabindex="0"}
$ docker buildx policy eval --platform linux/arm64 \
    docker-image://alpine:3.19
$ docker buildx policy eval --platform linux/arm64 --print \
    --fields image.labels docker-image://alpine:3.19
```

### [Reset automatic loading](#reset-automatic-loading) {#reset-automatic-loading .flex .items-center .gap-2}

To use only your specified policies and ignore automatic `.rego` files:

``` {.chroma tabindex="0"}
$ docker buildx build --policy reset=true,filename=custom.rego .
```

This skips `Dockerfile.rego` and loads only `custom.rego`.

### [Disable policies temporarily](#disable-policies-temporarily) {#disable-policies-temporarily .flex .items-center .gap-2}

Disable policy evaluation for testing or emergencies:

``` {.chroma tabindex="0"}
$ docker buildx build --policy disabled=true .
```

The build proceeds without any policy checks. Use this carefully - you\'re bypassing security controls.

## [Next steps](#next-steps) {#next-steps .flex .items-center .gap-2}

-   Write unit tests for your policies: [Test build policies](https://docs.docker.com/build/policies/testing/)
-   Debug policy failures: [Debugging](https://docs.docker.com/build/policies/debugging/)
-   Browse working examples: [Example policies](https://docs.docker.com/build/policies/examples/)
-   Reference all input fields: [Input reference](https://docs.docker.com/build/policies/inputs/)
