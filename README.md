# dcryptoniun Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for **Altair App Store** (`Mayank Meena (@dcryptoniun)`).

## Installation

```powershell
scoop bucket add dcryptoniun https://github.com/dcryptoniun/scoop-bucket
scoop install dcryptoniun/altair
```

## Available Packages

| Package | Version | Description |
| --- | --- | --- |
| [`altair`](https://github.com/dcryptoniun/AltairAppStore) | `0.5.6` | Fast, GPU-accelerated, 100% open-source Windows App Store built in pure Rust with GPUI. |

## Automation

This bucket follows the official `ScoopInstaller/BucketTemplate` CI and Excavator layout:
- `.github/workflows/ci.yml` validates JSON schemas and bucket formatting on every push and pull request.
- `.github/workflows/excavator.yml` updates manifests via `checkver`/`autoupdate` both on schedule and immediately via `repository_dispatch` (`altair-release`).
