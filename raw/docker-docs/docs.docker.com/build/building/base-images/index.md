---
{"title": "Base images", "url": "https://docs.docker.com/build/building/base-images/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# syntax=docker/dockerfile:1
FROM scratch
ADD hello /
CMD ["/hello"]
```

Assuming an executable binary named `hello` exists at the root of the [build context](https://docs.docker.com/build/concepts/context/) . You can build this Docker image using the following `docker build` command:

``` {.chroma tabindex="0"}
$ docker build --tag hello .
```

To run your new image, use the `docker run` command:

``` {.chroma tabindex="0"}
$ docker run --rm hello
```

This example image can only be successfully executed as long as the `hello` binary doesn\'t have any runtime dependencies. Computer programs tend to depend on certain other programs or resources to exist in the runtime environment. For example:

-   Programming language runtimes
-   Dynamically linked C libraries
-   CA certificates

When building a base image, or any image, this is an important aspect to consider. And this is why creating a base image using `FROM scratch` can be difficult, for anything other than small, simple programs. On the other hand, it\'s also important to include only the things you need in your image, to reduce the image size and attack surface.

## [Create a full image using tar](#create-a-full-image-using-tar) {#create-a-full-image-using-tar .flex .items-center .gap-2}

In general, start with a working machine that is running the distribution you\'d like to package as a base image, though that is not required for some tools like Debian\'s [Debootstrap](https://wiki.debian.org/Debootstrap) , which you can also use to build Ubuntu images.

For example, to create an Ubuntu base image using the `noble` codename for Ubuntu 24.04, run the following commands. Replace `noble` with the codename for the Ubuntu release you want to import:

``` {.chroma tabindex="0"}
$ sudo debootstrap noble noble > /dev/null
$ sudo tar -C noble -c . | docker import - noble

sha256:81ec9a55a92a5618161f68ae691d092bf14d700129093158297b3d01593f4ee3

$ docker run noble cat /etc/lsb-release

DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=24.04
DISTRIB_CODENAME=noble
DISTRIB_DESCRIPTION="Ubuntu 24.04.2 LTS"
```

There are more example scripts for creating base images in [the Moby GitHub repository](https://github.com/moby/moby/blob/master/contrib) .

## [More resources](#more-resources) {#more-resources .flex .items-center .gap-2}

For more information about building images and writing Dockerfiles, see:

-   [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
-   [Dockerfile best practices](https://docs.docker.com/build/building/best-practices/)
-   [Docker Official Images](https://docs.docker.com/docker-hub/image-library/trusted-content/#docker-official-images)
