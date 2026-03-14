# iosevka-fonts RPM package

This repository contains the RPM package files for
[Iosevka](https://github.com/be5invis/Iosevka) - an open-source, sans-serif +
slab-serif, monospace + quasi‑proportional typeface family, designed for
writing code, using in terminals, and preparing technical documents.

## Installation

RPM packages are built in [OBS](https://build.opensuse.org/) and available for
installation:

* AlmaLinux OS 10 and other EL 10 derivatives:
  ```shell
  $ sudo dnf config-manager --add-repo https://download.opensuse.org/repositories/home:/R3XDW:/desktop:/EL:/10/AlmaLinux_10/home:R3XDW:desktop:EL:10.repo

  $ sudo rpm --import https://download.opensuse.org/repositories/home:/R3XDW:/desktop:/EL:/10/AlmaLinux_10/repodata/repomd.xml.key

  $ sudo dnf install iosevka-fonts iosevka-slab-fonts iosevka-ss08-fonts
  ```

## Licensing

* The `Iosevka` upstream project is licensed under
  [SIL Open Font License 1.1](https://github.com/be5invis/Iosevka/blob/main/LICENSE.md).
* The RPM package files in this repository are licensed under
  [MIT](LICENSE).
