# CasaOS v0.4.15 - ARM Architecture

Universal CasaOS package with non-systemd init system support for ARM-based devices.

## Installation

### Debian Package Installation
```bash
sudo dpkg -i casaos-*.deb
sudo apt-get install -f  # Fix dependencies if needed
```

### Manual Installation from Tarball
```bash
tar xzf casaos-*.tar.gz
cd casaos-*
sudo ./install.sh
```

## Architecture Support

This package is built for **ARM** architecture and supports:
- Raspberry Pi (ARM64/ARM7)
- ARM-based SBCs (Single Board Computers)
- ARM servers and development boards

## Init System Compatibility

Supports various non-systemd init systems including:
- **SysVinit** - Traditional System V init
- **OpenRC** - Gentoo/Alpine-style init
- **Upstart** - Ubuntu legacy init
- **runit** - Void Linux init
- **s6** - skarnet.org's supervision suite

## Source Code

Full source code is available in the `source-code/` directory of this repository.

## Requirements

- Docker or Podman
- 1GB+ RAM recommended
- Network connectivity

## License

Apache License 2.0

See LICENSE and NOTICE files for full licensing information.

## Support

- Official CasaOS: https://github.com/IceWhaleTech/CasaOS
- Report issues: Create an issue in this repository
