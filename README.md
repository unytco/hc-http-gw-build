# hc-http-gw-build

This repository publishes [Holochain's HTTP gateway](https://github.com/holochain/hc-http-gw) as a Linux x86_64 binary.

A tag `v<version>` builds version `<version>` of the crate [`holochain_http_gateway`](https://crates.io/crates/holochain_http_gateway) on Ubuntu 24.04 with `cargo install --locked`. The source is upstream's, unchanged. The release holds the binary as `hc-http-gw` and the upstream license.

## Verify a download

```sh
gh attestation verify hc-http-gw --repo unytco/hc-http-gw-build \
  --signer-workflow unytco/hc-http-gw-build/.github/workflows/release.yml \
  --source-ref refs/tags/v<version>
sha256sum hc-http-gw
```

The first command proves that `release.yml`, run for the tag `v<version>`, attested the file. The SHA-256 must match the digest that the release shows for the asset.
