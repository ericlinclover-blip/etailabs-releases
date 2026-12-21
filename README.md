# ETAI Labs Release Manifests

This repository only stores the **Ed25519-signed release manifests** for ETAI Labs — no code, no secrets, no private data.

- Each GitHub Release carries a `manifest.json` asset: version, channel, release notes and the manifest's digital signature.
- Production servers fetch the latest manifest from
  `https://github.com/ericlinclover-blip/etailabs-releases/releases/latest/download/manifest.json`
  and only accept it when the signature verifies against the trusted public key (held offline by the release signer).
- Development-phase releases use `channel: beta` and may omit registry images (source-deployed). Once an image registry exists, future manifests pin images by digest.
