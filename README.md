# ZeroUnseen: the public record of every release

[ZeroUnseen](https://zerounseen.com) watches Linux servers: one agent on every server, one hub that shows the fleet. It is made by MG Group. The code is closed; this repository is the part of every release that anyone may check.

For each version, in `releases/VERSION/`:

| File | What it is |
|---|---|
| `stable.txt` | the signed manifest, byte for byte as zerounseen.com/dl served it |
| `manifest.json` | the same manifest, readable: version, time of signing, every binary's address, size and SHA-256 |
| `SHA256SUMS` | the checksums of every binary, package (`.deb`), SBOM and of the manifest itself |
| `zerounseen-linux-*.cdx.json` | the software bill of materials of each binary (CycloneDX 1.6) |
| `THIRD_PARTY_NOTICES.txt` | the open-source components and their licences |
| `*.sigstore.json` | proof that the manifest and each SBOM are in the public transparency log (from 1.37.101 on) |

`keys/` holds the public keys and how to recognise them. [RELEASES.md](RELEASES.md) lists the versions.

## Why this exists

A signature says that the holder of the key approved a file. It does not say that everyone was given the same file. This repository does: what we signed is written down here once, in public, and git's history shows any later change. If the binary on your server is not in `SHA256SUMS` of its version, it did not come from us.

## Check your own server

```sh
# the version and the checksum of what runs
zerounseen version
sha256sum "$(command -v zerounseen)"

# the same checksum must be in this repository
curl -fsS https://raw.githubusercontent.com/zerounseen/releases/main/releases/VERSION/SHA256SUMS | grep zerounseen-linux
```

Check a download before you install it:

```sh
curl -fsSO https://zerounseen.com/dl/VERSION/zerounseen-linux-amd64
curl -fsS https://raw.githubusercontent.com/zerounseen/releases/main/releases/VERSION/SHA256SUMS | sha256sum -c --ignore-missing
```

The key of the APT repository:

```sh
gpg --show-keys --with-fingerprint /usr/share/keyrings/mg-group-packages.gpg
# 85B7 E20F 0325 57DC E1DA  4D5D 6882 6405 F59B A7E5
```

## The public transparency log

Every manifest and SBOM is also signed with our cosign key, and each signature is written into Sigstore's public log (Rekor), which nobody can edit or take back. A signature made with our key that is not one of our releases would show there, so a stolen key cannot sign in silence. To check a file against the log, with [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) and the files of a version from this repository:

```sh
cosign verify-blob --key keys/zerounseen-cosign.pub \
  --bundle releases/VERSION/stable.txt.sigstore.json releases/VERSION/stable.txt
```

More, with what runs on a server and what leaves your network: https://zerounseen.com/security.html

## How a record is made

After a version is public, a script reads everything back from the public addresses and checks it on the way: the manifest against the release key, every binary against the manifest, every SBOM against its binary, the packages' checksums from the signed index of the APT repository. Only then is it committed here. No key is needed to write a record, and none is kept in this repository.

## Found something wrong?

See [SECURITY.md](SECURITY.md). For anything else: info@mg-group.ltd.

© 2026 MG Group. ZeroUnseen is licensed, not sold: https://zerounseen.com/terms.html
