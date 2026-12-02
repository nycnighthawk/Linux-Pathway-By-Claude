---
{"title": "Use CA certificates with Docker", "url": "https://docs.docker.com/engine/network/ca-certs/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# Install the ca-certificate package
RUN apt-get update && apt-get install -y ca-certificates
# Copy the CA certificate from the context to the build container
COPY your_certificate.crt /usr/local/share/ca-certificates/
# Update the CA certificates in the container
RUN update-ca-certificates
```

### [Add certificates to containers](#add-certificates-to-containers) {#add-certificates-to-containers .flex .items-center .gap-2}

> Note
>
> The following commands are for an Ubuntu-based container. If your container uses a different Linux distribution, use equivalent commands for package management (`apt-get`, `update-ca-certificates`, and so on).

To add a CA certificate to a running Linux container:

1.  Download the CA certificate for your MITM proxy software.

2.  If the certificate is in a format other than `.crt`, convert it to `.crt` format:

    Example command

    ``` {.chroma tabindex="0"}
    $ openssl x509 -in cacert.der -inform DER -out myca.crt
    ```

3.  Copy the certificate into the running container:

    ``` {.chroma tabindex="0"}
    $ docker cp myca.crt <containerid>:/tmp
    ```

4.  Attach to the container:

    ``` {.chroma tabindex="0"}
    $ docker exec -it <containerid> sh
    ```

5.  Ensure the `ca-certificates` package is installed (required for updating certificates):

    ``` {.chroma tabindex="0"}
    # apt-get update && apt-get install -y ca-certificates
    ```

6.  Copy the certificate to the correct location for CA certificates:

    ``` {.chroma tabindex="0"}
    # cp /tmp/myca.crt /usr/local/share/ca-certificates/root_cert.crt
    ```

7.  Update the CA certificates:

    ``` {.chroma tabindex="0"}
    # update-ca-certificates
    ```

    Example output

    ``` {.chroma tabindex="0"}
    Updating certificates in /etc/ssl/certs...
    rehash: warning: skipping ca-certificates.crt, it does not contain exactly one certificate or CRL
    1 added, 0 removed; done.
    ```

8.  Verify that the container can communicate via the MITM proxy:

    ``` {.chroma tabindex="0"}
    # curl https://example.com
    ```

    Example output

    ``` {.chroma tabindex="0"}
    <!doctype html>
    <html>
    <head>
        <title>Example Domain</title>
    ...
    ```
