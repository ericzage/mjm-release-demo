# mjm-release-demo

This repository hosts two releases of a small Java program built with `mjm`, now called Jeno. The program prints its version so you can confirm which bundle ran. The application bundles, installer and release manifests are on the tagged release pages.

| Release | Published assets | Output recorded by the maintainer |
| --- | --- | --- |
| [v0.1.0](https://github.com/dzb/mjm-release-demo/releases/tag/v0.1.0) | Bundle, SHA-256 digest, `release.json`, `setup.sh` | `release-demo 0.1.0 ok` |
| [v0.1.1](https://github.com/dzb/mjm-release-demo/releases/tag/v0.1.1) | The same four assets, a minisign public key, and signatures for the bundle, manifest and installer | `release-demo 0.1.1 ok` |

## Inspect the signed release

The following commands use GitHub CLI, minisign and tar. They download v0.1.1 into a new directory, check its three signatures against the published demo key, and list the archive contents. You can compare the public key with a copy obtained independently to establish who signed the files.

```sh
(
  set -eu
  workdir=$(mktemp -d)
  cd "$workdir"
  gh release download v0.1.1 --repo dzb/mjm-release-demo
  archive=release-demo-0.1.1.tar.gz
  for asset in "$archive" release.json setup.sh; do
    minisign -V -p minisign.pub -m "$asset" -x "$asset.minisig"
  done
  tar -tzf "$archive"
  printf 'Downloaded files: %s\n' "$workdir"
)
```

The maintainer recorded the installation under a temporary home directory using JDK 25. The historical test record names this repository and its `setup.sh` installer. The release command in the same source revision generates the assets. [End-to-end test record](https://github.com/dzb/jeno-cargo/blob/672b0a71e22dda097b75ee2fb50674c95e4a462e/docs/release-e2e.md) · [Release generator](https://github.com/dzb/jeno-cargo/blob/672b0a71e22dda097b75ee2fb50674c95e4a462e/src/main/java/com/jujin/mjm/cli/ReleaseCommand.java)
