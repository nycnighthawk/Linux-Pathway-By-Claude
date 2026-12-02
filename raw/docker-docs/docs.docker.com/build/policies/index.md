---
{"title": "Validating build inputs with policies", "url": "https://docs.docker.com/build/policies/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# Allow any local inputs for this build
# For example: a local build context, or a local Dockerfile
allow if input.local

# Allow images, but only if they have provenance attestations
allow if {
    input.image.hasProvenance
}

decision := {"allow": allow}
```

If the Dockerfile associated with this policy references an image with no provenance attestation in a `FROM` instruction, the policy would be violated and the build would fail.

## [How policies work](#how-policies-work) {#how-policies-work .flex .items-center .gap-2}

When you run `docker buildx build`, Buildx:

1.  Resolves all build inputs (images, Git repos, HTTP downloads)
2.  Looks for a policy file matching your Dockerfile name (e.g., `Dockerfile.rego`)
3.  Evaluates each input against the policy before the build starts
4.  Allows the build to proceed only if all inputs pass the policy

Policies are written in Rego (Open Policy Agent\'s policy language). You don\'t need to be a Rego expert - the [Introduction](https://docs.docker.com/build/policies/intro/) tutorial teaches you everything needed.

Policy files live alongside your Dockerfile:

``` {.chroma tabindex="0"}
project/
├── Dockerfile
├── Dockerfile.rego
└── src/
```

No additional configuration is needed - Buildx automatically finds and loads the policy when you build.

## [Use cases](#use-cases) {#use-cases .flex .items-center .gap-2}

Build policies help you enforce security and compliance requirements on your Docker builds. Common scenarios where policies provide value:

### [Enforce base image standards](#enforce-base-image-standards) {#enforce-base-image-standards .flex .items-center .gap-2}

Require all production Dockerfiles to use specific, approved base images with digest references. Prevent developers from using arbitrary images that haven\'t been vetted by your security team.

### [Validate third-party dependencies](#validate-third-party-dependencies) {#validate-third-party-dependencies .flex .items-center .gap-2}

When your build downloads files, libraries, or tools from the internet, verify they come from trusted sources and match expected checksums or signatures. This protects against supply chain attacks where an upstream dependency is compromised.

### [Ensure signed releases](#ensure-signed-releases) {#ensure-signed-releases .flex .items-center .gap-2}

Require that all dependencies have valid signatures from trusted parties.

-   Check GPG signatures for Git repositories you clone in your builds
-   Verify provenance attestation signatures with Sigstore

### [Meet compliance requirements](#meet-compliance-requirements) {#meet-compliance-requirements .flex .items-center .gap-2}

Some regulatory frameworks require evidence that you validate your build inputs. Build policies give you an auditable, declarative way to demonstrate you\'re checking dependencies against security standards.

### [Separate development and production rules](#separate-development-and-production-rules) {#separate-development-and-production-rules .flex .items-center .gap-2}

Apply stricter validation for production builds while allowing more flexibility during development. The same policy file can contain conditional rules based on build context or target.

## [Get started](#get-started) {#get-started .flex .items-center .gap-2}

Ready to start writing policies? The [Introduction](https://docs.docker.com/build/policies/intro/) tutorial walks you through creating your first policy and teaches the Rego basics you need.

For practical usage guidance, see [Using build policies](https://docs.docker.com/build/policies/usage/) .

For practical examples you can copy and adapt, see the [Example policies](https://docs.docker.com/build/policies/examples/) library.
