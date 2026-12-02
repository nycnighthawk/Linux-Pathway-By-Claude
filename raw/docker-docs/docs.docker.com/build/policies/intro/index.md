---
{"title": "Introduction to build policies", "url": "https://docs.docker.com/build/policies/intro/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# Allow downloads from example.com
allow if {
    input.http.host == "example.com"
}

# Also allow downloads from api.github.com
allow if {
    input.http.host == "api.github.com"
}
```

This works like OR - the input can match the first rule OR the second rule.

## [Access input fields](#access-input-fields) {#access-input-fields .flex .items-center .gap-2}

The `input` object gives you access to information about build inputs. The structure depends on the input type:

-   `input.http` - Files downloaded with `ADD https://...`
-   `input.image` - Container images from `FROM` or `COPY --from`
-   `input.git` - Git repositories from `ADD git://...` or build context
-   `input.local` - Local file context

Refer to the [Input reference](https://docs.docker.com/build/policies/inputs/) for all available input fields.

For HTTP downloads, you can access:

  Key                   Description                          Example
  --------------------- ------------------------------------ ----------------------------------
  `input.http.url`      The full URL                         `https://example.com/index.html`
  `input.http.schema`   The protocol (HTTP/HTTPS)            `https`
  `input.http.host`     The hostname                         `example.com`
  `input.http.path`     The URL path, including parameters   `/index.html`

Update your policy to require HTTPS:

``` {.chroma tabindex="0"}
package docker

default allow := false

allow if {
    input.http.host == "example.com"
    input.http.schema == "https"
}

decision := {"allow": allow}
```

Now the policy requires both the hostname to be `example.com` and the protocol to be HTTPS. HTTP URLs (without TLS) would fail the policy check.

## [Pattern matching and strings](#pattern-matching-and-strings) {#pattern-matching-and-strings .flex .items-center .gap-2}

Rego provides [built-in functions](https://www.openpolicyagent.org/docs/policy-language#built-in-functions) for pattern matching. Use `startswith()` to match URL prefixes:

``` {.chroma tabindex="0"}
allow if {
    startswith(input.http.url, "https://example.com/")
}
```

This allows any URL that starts with `https://example.com/`.

Use `regex.match()` for complex patterns:

``` {.chroma tabindex="0"}
allow if {
    regex.match(`^https://example\.com/.+\.json$`, input.http.url)
}
```

This matches URLs that:

-   Start with `https://example.com/`
-   End with `.json`
-   Have at least one character between the domain and extension

## [Policy file location](#policy-file-location) {#policy-file-location .flex .items-center .gap-2}

Policy files live adjacent to the Dockerfile they validate, using the naming pattern `<dockerfile-name>.rego`:

``` {.chroma tabindex="0"}
project/
├── Dockerfile           # Main Dockerfile
├── Dockerfile.rego      # Policy for Dockerfile
├── lint.Dockerfile      # Linting Dockerfile
└── lint.Dockerfile.rego # Policy for lint.Dockerfile
```

When you build, Buildx automatically loads the corresponding policy file:

``` {.chroma tabindex="0"}
$ docker buildx build -f Dockerfile .        # Loads Dockerfile.rego
$ docker buildx build -f lint.Dockerfile .   # Loads lint.Dockerfile.rego
```

## [Next steps](#next-steps) {#next-steps .flex .items-center .gap-2}

You now understand how to write basic build policies for HTTP resources. To continue learning:

-   Apply and test policies: [Using build policies](https://docs.docker.com/build/policies/usage/)
-   Learn [Image validation](https://docs.docker.com/build/policies/validate-images/) to validate container images from `FROM` instructions
-   Learn [Git validation](https://docs.docker.com/build/policies/validate-git/) to validate Git repositories used in builds
-   See [Example policies](https://docs.docker.com/build/policies/examples/) for copy-paste-ready policies covering common scenarios
-   Write unit tests for your policies: [Test build policies](https://docs.docker.com/build/policies/testing/)
-   Debug policy failures: [Debugging](https://docs.docker.com/build/policies/debugging/)
-   Read the [Input reference](https://docs.docker.com/build/policies/inputs/) for all available input fields
-   Check the [Built-in functions](https://docs.docker.com/build/policies/built-ins/) for signature verification, attestations, and other security checks
