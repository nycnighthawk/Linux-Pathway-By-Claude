---
{"title": "Functions", "url": "https://docs.docker.com/build/bake/funcs/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# docker-bake.hcl
variable "REPO" {
  default = "user/repo"
}

function "tag" {
  params = [tag]
  result = ["${REPO}:${tag}"]
}

target "webapp" {
  tags = tag("v1")
}
```

Printing the Bake file with the `--print` flag shows that the `tag` function uses the value of `REPO` to set the prefix of the tag.

``` {.chroma tabindex="0"}
$ docker buildx bake --print webapp
```

``` {.chroma tabindex="0"}
{
  "group": {
    "default": {
      "targets": ["webapp"]
    }
  },
  "target": {
    "webapp": {
      "context": ".",
      "dockerfile": "Dockerfile",
      "tags": ["user/repo:v1"]
    }
  }
}
```
