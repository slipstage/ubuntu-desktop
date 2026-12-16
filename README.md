## ubuntu

[![ubuntu lts](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-lts.yml/badge.svg?branch=main)](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-lts.yml)
[![ubuntu latest](https://github.com/slipstage/ubuntu/actions/workflows/ubuntu-latest.yml/badge.svg?branch=main)](https://github.com/slipstage/ubuntu/actions/workflows/ubuntu-latest.yml)

ubuntu desktop slips, built with [slipstage](https://github.com/slipstage/slipstage) every week for amd64.

| slip | desktop | release |
| --- | --- | --- |
| `ghcr.io/slipstage/ubuntu-desktop/minimal:lts` | `ubuntu-desktop-minimal` | newest lts |
| `ghcr.io/slipstage/ubuntu/minimal:latest` | `ubuntu-desktop-minimal` | newest |
| `ghcr.io/slipstage/ubuntu-desktop/full:lts` | `ubuntu-desktop` | newest lts |
| `ghcr.io/slipstage/ubuntu/full:latest` | `ubuntu-desktop` | newest |

each also has the snaps that ubuntu preinstalls.

the lts slips are for amd64 and arm64, and also have their version as a tag, `26.04`.

### pull

```shell
oras pull --platform linux/amd64 ghcr.io/slipstage/ubuntu-desktop/minimal:lts
```

use `linux/arm64` for arm. without a platform, both are pulled.
