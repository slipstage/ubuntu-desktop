## <img src="ubuntu-logo.svg" alt="" height="28"> Ubuntu desktop

ubuntu desktop slips, built with [slipstage](https://github.com/slipstage/slipstage) every week for amd64 and arm64.

| slip | desktop | packages |
| --- | --- | --- |
| `ghcr.io/slipstage/ubuntu-desktop/minimal` | Ubuntu GNOME | `ubuntu-desktop-minimal` |
| `ghcr.io/slipstage/ubuntu-desktop/full` | Ubuntu GNOME | `ubuntu-desktop` |

each also has the snaps that ubuntu preinstalls, except any that its architecture doesn't have.

each slip has three tags:

| tag | release |
| --- | --- |
| `lts` | newest LTS |
| `latest` | newest release |
| `devel` | development release |

their versions are tags too: `26.04` for lts, `26.10` for latest, and `27.04` for devel.

### builds

| slip | lts | latest | devel |
| --- | --- | --- | --- |
| `minimal` | [![ubuntu minimal lts](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-minimal-lts.yml/badge.svg?branch=main)](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-minimal-lts.yml) | [![ubuntu minimal latest](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-minimal-latest.yml/badge.svg?branch=main)](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-minimal-latest.yml) | [![ubuntu minimal devel](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-minimal-devel.yml/badge.svg?branch=main)](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-minimal-devel.yml) |
| `full` | [![ubuntu full lts](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-full-lts.yml/badge.svg?branch=main)](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-full-lts.yml) | [![ubuntu full latest](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-full-latest.yml/badge.svg?branch=main)](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-full-latest.yml) | [![ubuntu full devel](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-full-devel.yml/badge.svg?branch=main)](https://github.com/slipstage/ubuntu-desktop/actions/workflows/ubuntu-full-devel.yml) |

### pull

```shell
oras pull --platform linux/amd64 ghcr.io/slipstage/ubuntu-desktop/minimal:lts
```

use `linux/arm64` for arm. without a platform, both are pulled.
