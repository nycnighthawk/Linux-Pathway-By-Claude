---
{"title": "Reproducible builds", "url": "https://docs.docker.com/build/building/reproducible-builds/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# syntax=docker/dockerfile:1
ARG SOURCE_DATE_EPOCH=1704067200
FROM alpine
```

An explicit caller-provided value takes precedence over the Dockerfile default.

### [Derive the timestamp from the build context](#derive-the-timestamp-from-the-build-context) {#derive-the-timestamp-from-the-build-context .flex .items-center .gap-2}

Set `SOURCE_DATE_EPOCH=context` to derive a timestamp from the main build context:

-   Git contexts use the commit timestamp.
-   HTTP contexts use the `Last-Modified` header. For an archive without that header, BuildKit uses the newest archive entry\'s modification time.
-   Local contexts leave `SOURCE_DATE_EPOCH` unset, including checked-out Git repositories passed as local directories.

Pass `--build-arg SOURCE_DATE_EPOCH=context` or define `ARG SOURCE_DATE_EPOCH=context` before the first `FROM` instruction. For local contexts, pass a numeric timestamp instead.

For CI examples, see [Reproducible builds with GitHub Actions](https://docs.docker.com/build/ci/github-actions/reproducible-builds/) .
