# QuantumIPoEBNG

Public release repository for the **QuantumTouch BNG** turnkey installer bundle.

QuantumBNG is a software Broadband Network Gateway — DHCP + AAA + captive
portal + subscriber traffic metering on any x86 Linux box, driven by a
webui and powered by DPDK/VPP under the hood.

**This repository holds only the built installer tarballs.** Source lives
in private repos; only release artifacts are published here.

## Latest release

Grab the newest bundle from the [Releases page](https://github.com/Bluedot-Insight/quantumipoebng/releases).

## Install

```bash
# Download the tarball and checksum
curl -LO https://github.com/Bluedot-Insight/quantumipoebng/releases/download/v<VERSION>/quantumipoebng_v<VERSION>.tar.gz
curl -LO https://github.com/Bluedot-Insight/quantumipoebng/releases/download/v<VERSION>/quantumipoebng_v<VERSION>.tar.gz.sha256

# Verify
sha256sum -c quantumipoebng_v<VERSION>.tar.gz.sha256

# Extract and install
tar xzf quantumipoebng_v<VERSION>.tar.gz
cd quantumtouch-installer-<VERSION>
sudo ./install.sh
```

## Requirements

- Ubuntu 24.04 LTS (or Debian 12 with matching kernel)
- Linux kernel 6.8+ with hugepages support
- Intel x86_64 CPU with 4+ cores, at least 2 NICs (Intel or Mellanox for DPDK)
- 8 GB RAM minimum, 16 GB recommended
- Docker (installed automatically if absent)

## Support

- Docs: https://docs.bluedot-insight.com
- Email: alpha@bluedot-insight.com
