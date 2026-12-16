## <img src="ubuntu-logo.svg" alt="" height="28"> Ubuntu desktop

[![ubuntu lts](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-lts.yml/badge.svg?branch=main)](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-lts.yml)
[![ubuntu latest](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-latest.yml/badge.svg?branch=main)](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-latest.yml)

ubuntu desktop slips, built with [slipstage](https://github.com/slipstage/slipstage) every week for amd64 and arm64.

| slip | desktop | release |
| --- | --- | --- |
| `ghcr.io/slipstage/ubuntu-desktop/minimal:lts` | `ubuntu-desktop-minimal` | newest lts |
| `ghcr.io/slipstage/ubuntu-desktop/minimal:latest` | `ubuntu-desktop-minimal` | newest |
| `ghcr.io/slipstage/ubuntu-desktop/full:lts` | `ubuntu-desktop` | newest lts |
| `ghcr.io/slipstage/ubuntu-desktop/full:latest` | `ubuntu-desktop` | newest |

each also has the snaps that ubuntu preinstalls, except any that its architecture doesn't have.

their versions are tags too: `26.04` for lts, and `26.10` for latest.

### pull

```shell
oras pull --platform linux/amd64 ghcr.io/slipstage/ubuntu-desktop/minimal:lts
```

use `linux/arm64` for arm. without a platform, both are pulled.
