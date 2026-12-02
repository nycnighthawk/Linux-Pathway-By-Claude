---
{"title": "Remote Bake file definition", "url": "https://docs.docker.com/build/bake/remote-definition/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# local.hcl
target "default" {
  args = {
    HELLO = "foo"
  }
}
```

The following example uses `-f` to specify two Bake definitions:

-   `-f bake.hcl`: this definition is loaded relative to the Git URL.
-   `-f cwd://local.hcl`: this definition is loaded relative to the current working directory where the Bake command is executed.

``` {.chroma tabindex="0"}
docker buildx bake -f bake.hcl -f cwd://local.hcl "https://github.com/crazy-max/buildx.git#remote-with-local" --print
```

``` {.chroma tabindex="0"}
{
  "target": {
    "default": {
      "context": "https://github.com/crazy-max/buildx.git#remote-with-local",
      "dockerfile": "Dockerfile",
      "args": {
        "HELLO": "foo"
      },
      "target": "build",
      "output": [
        {
          "type": "cacheonly"
        }
      ]
    }
  }
}
```

One case where combining local and remote Bake definitions becomes necessary is when you\'re building with a remote Bake definition in GitHub Actions and want to use the [metadata-action](https://github.com/docker/metadata-action) to generate tags, annotations, or labels. The metadata action generates a Bake file available in the runner\'s local Bake execution context. To use both the remote definition and the local \"metadata-only\" Bake file, specify both files and use the `cwd://` prefix for the metadata Bake file:

``` {.chroma tabindex="0"}
      - name: Build
        uses: docker/bake-action@v7
        with:
          files: |
            ./docker-bake.hcl
            cwd://${{ steps.meta.outputs.bake-file }}
          targets: build
```

## [Remote definition in a private repository](#remote-definition-in-a-private-repository) {#remote-definition-in-a-private-repository .flex .items-center .gap-2}

If you want to use a remote definition that lives in a private repository, you may need to specify credentials for Bake to use when fetching the definition.

If you can authenticate to the private repository using the default `SSH_AUTH_SOCK`, then you don\'t need to specify any additional authentication parameters for Bake. Bake automatically uses your default agent socket.

For authentication using an HTTP token, or custom SSH agents, use the following environment variables to configure Bake\'s authentication strategy:

-   [`BUILDX_BAKE_GIT_AUTH_TOKEN`](https://docs.docker.com/build/building/variables/#buildx_bake_git_auth_token)
-   [`BUILDX_BAKE_GIT_AUTH_HEADER`](https://docs.docker.com/build/building/variables/#buildx_bake_git_auth_header)
-   [`BUILDX_BAKE_GIT_SSH`](https://docs.docker.com/build/building/variables/#buildx_bake_git_ssh)

For HTTP authentication, Bake also uses these credentials for Git build contexts on the same host as the remote definition. Private Git contexts on other hosts need separate credentials. See the [token reference](https://docs.docker.com/build/building/variables/#buildx_bake_git_auth_token) for details.
