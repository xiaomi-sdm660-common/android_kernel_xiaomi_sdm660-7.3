# Android Common Kernel (ACK) - `android18-7.3-lts` Mirror

Automated full-history mirror of the official Android Common Kernel (`android18-7.3-lts`) from [Android GoogleSource](https://googlesource.com).

## Repository Structure
* **`mirror`** *(Default Branch)*: Contains the GitHub Actions synchronization workflow and repository documentation.
* **`android18-7.3-lts`**: Full-history mirror of the upstream ACK 7.3 LTS kernel source.

## Usage

### Clone the Kernel Source
To clone the `android18-7.3-lts` branch directly (recommended with `--depth=1` for faster downloads):
```bash
git clone --depth=1 -b android18-7.3-lts https://github.com<USERNAME>/<NAME_REPO>.git
```

To clone with the full commit history:
```bash
git clone --single-branch -b android18-7.3-lts https://github.com<USERNAME>/<NAME_REPO>.git
```

## Synchronization
This repository is automatically synced daily via GitHub Actions from:
* **Upstream Source:** `https://googlesource.com`
* **Target Branch:** `android18-7.3-lts`
