# zerounseen-desktop

The releases of ZeroUnseen for the Linux desktop: for each version, the SHA-256 of its packages, the SBOM of each binary (CycloneDX), the notices of the open-source code inside, and the bundles of the public transparency log (`FILE.sigstore.json`, verified with `keys/zerounseen-cosign.pub`).

The packages themselves are in the APT repository (`sudo apt install zerounseen-desktop`) and at `https://zerounseen.com/dl/desktop/VERSION/`.

```
cosign verify-blob --key keys/zerounseen-cosign.pub \
  --bundle desktop/VERSION/SHA256SUMS.sigstore.json desktop/VERSION/SHA256SUMS
```
