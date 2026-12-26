# Changelog

All notable changes to this project will be documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Changed

- The browser now loads js-yaml 5.5.1. Imported and exported YAML is unchanged.

---

## [1.0.6] - 2026-12-26

Security patch for the container image: rebuilt to pick up Debian's shadow
4.17.5 update (`passwd`, `login.defs`), which fixes CVE-2026-150246.

---

## [1.0.5] - 2026-12-12

Security patch for the container image: rebuilt to pick up Debian's OpenSSL
3.5.10 update, which fixes CVE-2026-107494 and CVE-2026-124709. FastAPI's
minimum version is raised to 0.165.0.

---

## [1.0.4] - 2026-11-30

Security patch for the container image: rebuilt to pick up Debian's fix for
CVE-2026-124851 in `libzstd1`.

---

## [1.0.3] - 2026-11-09

Security patch for the container image: it now upgrades its Debian packages
at build time, and release builds skip the layer cache, so a release picks up
OS security fixes before the Python base image does.

---

## [1.0.2] - 2026-11-02

Security patch: the browser now loads js-yaml 4.3.2, which fixes
denial-of-service advisories reachable by importing a crafted YAML file.

---

## [1.0.1] - 2026-11-02

Security patch for the container image: it no longer ships setuptools or wheel,
and picks up current Debian security fixes from a rebuilt base image, which
clears all fixable HIGH and CRITICAL CVEs in a Trivy scan.

---

## [1.0.0] - 2026-08-23

Initial release of **loom**: a Python simulator for an IPv4 autonomous
system, driven by a YAML topology and an interactive web UI. It covers
multi-router simulation, a loom-OSPF link-state protocol, NAT and routing
policy, failure injection, per-device terminals, and packet animation on
an SVG canvas. Ships as a source checkout and as a container image
(`ghcr.io/lukius/loom`). See the [README](README.md) and [`docs/`](docs/)
for details.

[Unreleased]: https://github.com/lukius/loom/compare/v1.0.6...HEAD
[1.0.6]: https://github.com/lukius/loom/releases/tag/v1.0.6
[1.0.5]: https://github.com/lukius/loom/releases/tag/v1.0.5
[1.0.4]: https://github.com/lukius/loom/releases/tag/v1.0.4
[1.0.3]: https://github.com/lukius/loom/releases/tag/v1.0.3
[1.0.2]: https://github.com/lukius/loom/releases/tag/v1.0.2
[1.0.1]: https://github.com/lukius/loom/releases/tag/v1.0.1
[1.0.0]: https://github.com/lukius/loom/releases/tag/v1.0.0
