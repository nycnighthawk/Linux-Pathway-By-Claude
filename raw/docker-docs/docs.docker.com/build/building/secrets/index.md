---
{"title": "Build secrets", "url": "https://docs.docker.com/build/building/secrets/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# syntax=docker/dockerfile:1
FROM alpine
ADD git@github.com:me/myprivaterepo.git /src/
```

To pass an SSH socket the build, you use the [`docker build --ssh` flag](/reference/cli/docker/buildx/build/#ssh) , or equivalent options for [Bake](https://docs.docker.com/build/bake/reference/#targetssh) .

``` {.chroma tabindex="0"}
$ docker buildx build --ssh default .
```

## [Git authentication for remote contexts](#git-authentication-for-remote-contexts) {#git-authentication-for-remote-contexts .flex .items-center .gap-2}

BuildKit supports two pre-defined build secrets, `GIT_AUTH_TOKEN` and `GIT_AUTH_HEADER`. Use them to specify HTTP authentication parameters when building with remote, private Git repositories, including:

-   Building with a private Git repository as build context
-   Fetching private Git repositories in a build with `ADD`

For example, say you have a private GitHub repository at `https://github.com/example/todo-app.git`, and you want to run a build using that repository as the build context. An unauthenticated `docker build` command fails because the builder isn\'t authorized to pull the repository:

``` {.chroma tabindex="0"}
$ docker build https://github.com/example/todo-app.git
[+] Building 0.4s (1/1) FINISHED
 => ERROR [internal] load git source https://github.com/example/todo-app.git
------
 > [internal] load git source https://github.com/example/todo-app.git:
0.313 fatal: could not read Username for 'https://github.com': terminal prompts disabled
------
```

To authenticate the builder to GitHub, set the `GIT_AUTH_TOKEN` environment variable to contain a valid GitHub access token, and pass it as a secret to the build:

> Note
>
> `GIT_AUTH_TOKEN` and `GIT_AUTH_HEADER` are not compatible with GitLab\'s `CI_JOB_TOKEN`. GitLab CI job tokens require Basic authentication with the username `gitlab-ci-token`, but BuildKit always uses `x-access-token` as the username for Basic auth. Use a Personal Access Token instead.

``` {.chroma tabindex="0"}
$ GIT_AUTH_TOKEN=$(gh auth token) docker build \
  --secret id=GIT_AUTH_TOKEN \
  https://github.com/example/todo-app.git
```

The `GIT_AUTH_TOKEN` also works with `ADD` to fetch private Git repositories as part of your build:

``` {.chroma tabindex="0"}
FROM alpine
ADD https://github.com/example/todo-app.git /src
```

### [HTTP authentication scheme](#http-authentication-scheme) {#http-authentication-scheme .flex .items-center .gap-2}

BuildKit supports two Git authentication secrets:

-   **`GIT_AUTH_TOKEN`**: Uses Basic authentication with a fixed username of `x-access-token` (the GitHub-style default)
-   **`GIT_AUTH_HEADER`**: Uses the raw authorization header value you provide (works with any Git provider)

#### [Using GIT_AUTH_TOKEN (for example, GitHub)](#using-git_auth_token-for-example-github) {#using-git_auth_token-for-example-github .flex .items-center .gap-2}

When you use `GIT_AUTH_TOKEN`, BuildKit constructs a Basic authentication header using `x-access-token` as the user:

``` {.chroma tabindex="0"}
Authorization: Basic <base64("x-access-token:GIT_AUTH_TOKEN")>
```

This method works for providers that accept the `x-access-token` Basic auth pattern, such as GitHub. Example usage:

``` {.chroma tabindex="0"}
$ export GIT_AUTH_TOKEN=$(gh auth token)
$ docker build \
  --secret id=GIT_AUTH_TOKEN \
  https://github.com/example/todo-app.git
```

#### [Using GIT_AUTH_HEADER (custom authorization header)](#using-git_auth_header-custom-authorization-header) {#using-git_auth_header-custom-authorization-header .flex .items-center .gap-2}

When you use `GIT_AUTH_HEADER`, BuildKit uses the exact value you provide as the `Authorization` header:

``` {.chroma tabindex="0"}
Authorization: GIT_AUTH_HEADER
```

Example usage with GitLab CI/CD token:

``` {.chroma tabindex="0"}
$ export GIT_AUTH_HEADER="Basic $(echo -n "gitlab-ci-token:${CI_JOB_TOKEN}" | base64)"
$ docker build \
  --secret id=GIT_AUTH_HEADER \
  https://gitlab.com/example/todo-app.git
```

### [Multiple hosts](#multiple-hosts) {#multiple-hosts .flex .items-center .gap-2}

You can set the `GIT_AUTH_TOKEN` and `GIT_AUTH_HEADER` secrets on a per-host basis, which lets you use different authentication parameters for different hostnames. To specify a hostname, append the hostname as a suffix to the secret ID:

``` {.chroma tabindex="0"}
$ export GITHUB_TOKEN=$(gh auth token)
$ export GITLAB_AUTH_HEADER="Basic $(echo -n "gitlab-ci-token:${CI_JOB_TOKEN}" | base64)"
$ docker build \
  --secret id=GIT_AUTH_TOKEN.github.com,env=GITHUB_TOKEN \
  --secret id=GIT_AUTH_HEADER.gitlab.com,env=GITLAB_AUTH_HEADER \
  https://github.com/example/todo-app.git
```

## [HTTP authentication for `COPY` and `ADD`](#http-authentication-for-copy-and-add) {#http-authentication-for-copy-and-add .flex .items-center .gap-2}

To use secrets in `COPY` or `ADD` commands, you can create `HTTP_AUTH_TOKEN_<host>` or `HTTP_AUTH_HEADER_<host>` secrets for use when accessing the specified host. For example `HTTP_AUTH_TOKEN_127.0.0.1=token` will make requests to `127.0.0.1` add a header `Authorization: Bearer token`.

These variables follow the same convention as the [Git HTTP authentication scheme](#http-authentication-scheme) handling.
