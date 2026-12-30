<<<<<<< Updated upstream
sa-python
=========
=======
# ⚠️ DISCONTINUED — python2 is gone from every supported platform

**This role is sunset (2026-12-30).** sa-python's whole payload was the
**python2** toolchain (`python-pip`/`python-dev`, pre-2.7.9 SNI fixes, the
sgerrand alpine-pkg-glibc shim, chocolatey `python2`). Python 2 went EOL
2020-01-01 and the distros this repo targets have purged it — verified live
against the current test matrix (2026-12-30):

| Platform | Probe | Result |
|---|---|---|
| Ubuntu 24.04 (noble) | `apt-cache policy` / name search, live VM | **0 python2 packages** (removed from the archive after focal) |
| Debian 13 (trixie) | `apt-cache policy` / name search, live VM | **0 python2 packages** (dropped after bullseye) |
| Rocky 9 (EL9) | `dnf list available 'python2*'` + `dnf module list`, live VM | **no packages, no python2 module stream** (EL8 was the last EL with it) |
| Alpine 3.19 | `apk add --simulate python2`, live VM + APKINDEX | **`python2 (no such package)`** (removed after 3.16) |
| EPEL 9 | repo `primary.xml` repodata (2026-12-30) | **0 python2 packages** |
| deadsnakes PPA (noble) | published `Packages.gz` | **no python2 published** |
| upstream source | CPython 2.7.18 (final, source-only, 2020-01-01) | **no maintained build path** against OpenSSL 3 (noble/trixie ship OpenSSL 3; this role historically carried no source build — distro packages only) |

There is no python2 left to install on any matrix platform, and no maintained
source path to carry, so the role cannot do its job and is discontinued rather
than converted to python3 (a python3 bootstrap role already exists in this
family and is maintained: **[sa-python3](https://github.com/softasap/sa-python3)** —
use it for python3 + pip + virtualenv tooling).

The documentation below is preserved as-is for historical reference and for
consumers pinned to old releases.

---

# sa_python


>>>>>>> Stashed changes

[![Build Status](https://travis-ci.org/softasap/sa-python.svg?branch=master)](https://travis-ci.org/softasap/sa-python)
[![Includes support for Windows with PS5](https://img.shields.io/badge/Windows-Friendly-blue.svg)](https://img.shields.io/badge/Windows-Friendly-blue.svg)

installs and updates pip to the most recent version

Note: alpine support is experimental for now.

Example of usage (all parameters are optional)

Simple

```YAML
  roles:
    - {
        role: "sa-python"
      }
```

Advanced:

```YAML
  roles:
    - {
        role: "sa-python",
        option_install_epel: true
      }
```


# Windows support

For windows support we expect, that box is prepared for provisioning with ansible (best used with role  https://github.com/softasap/sa-box-bootstrap-win ,
but if you configured the same setup manually will work too )

Example of the typical windows play:

```YAML

vars:
  - root_dir: ..

  - ansible_connection: winrm
  - ansible_ssh_port: 5986
  - ansible_winrm_server_cert_validation: ignore
  - ansible_winrm_transport: ssl


pre_tasks:
  - debug: msg="Pre tasks section"

  - name: gather facts
    setup:

roles:
   - {
       role: "sa-python"
     }

```


Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generated.html

visit our blog at http://www.softasap.com/blog/archive.html
