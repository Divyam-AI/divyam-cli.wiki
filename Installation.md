# Installation

## Table of Contents

- [Docker](#docker)
- [macOS](#macos)
- [Linux](#linux)
- [Autocomplete](#autocomplete)
- [Verify Installation](#verify-installation)

---

This is a native application currently available for:
- Linux (debian and RHEL based) amd64
- Linux (debian and RHEL based) arm64
- macOS (Apple silicon M1/M2/M3/M4)
- macOS (Intel/amd64)

Download the appropriate artifact for the [latest release](https://github.com/Divyam-AI/divyam-cli/releases/latest) based on:
- your OS
- the CPU architecture (arm64, amd64). The Apple Silicon laptops use arm64 architecture.

---

## Docker

Run the CLI directly from the Docker image without a local installation:
```bash
docker run asia-south1-docker.pkg.dev/prod-benchmarking/divyam-public-docker-as1/divyam-cli:latest
```
or you can get into the container and run the divyam CLI commands
```
docker run -it --entrypoint /bin/bash asia-south1-docker.pkg.dev/prod-benchmarking/divyam-public-docker-as1/divyam-cli:latest
```

---

## macOS

* Apple Silicon arm64 (M1/M2/M3/M4) - Download the `divyam-cli-<version>.arm64.pkg` file.
* Apple amd64 - Download the `divyam-cli-<version>.x86_64.pkg` file.

### Finder

Locate the downloaded file in the Finder, launch the installer and follow the installation wizard to complete installation.

### Terminal

Install the package:
```shell
sudo installer -pkg divyam-cli-*.pkg -target /
```

---

## Linux

### Debian based distro

Download the `divyam-cli_<version>_amd64.deb` or `divyam-cli_<version>_arm64.deb` based on your architecture from the GitHub releases page.

Install the deb package:
```shell
sudo dpkg -i divyam*.deb
```

### RHEL based distro

Download the `divyam-cli-<version>.x86_64.rpm` or `divyam-cli-<version>.aarch64.rpm` based on your architecture from the GitHub releases page.

Install the RPM package:
```shell
sudo rpm -ivh divyam*.rpm
```

---

## Autocomplete

### Bash

To enable autocompletion for divyam, add the following line to your `~/.bashrc` (or `~/.bash_profile` on macOS):

**macOS:**
```shell
source /usr/local/etc/bash_completion.d/divyam
```

**Linux:**
```shell
source /etc/bash_completion.d/divyam
```

Then reload your shell configuration:
```shell
source ~/.bashrc    # or source ~/.bash_profile on macOS
```

### Zsh

To enable autocompletion for divyam, ensure the completion script is available and then add the following to your `~/.zshrc`:

**macOS:**
```shell
source /usr/local/etc/bash_completion.d/divyam
```

**Linux:**
```shell
source /etc/bash_completion.d/divyam
```

Then reload your shell configuration:
```shell
source ~/.zshrc
```

---

## Verify Installation

```shell
divyam --help
```

This should show something like this:
```shell
Usage: divyam [--help] [COMMAND]
Divyam CLI
      --help   display help message
Commands:
  org         Manage orgs
  sa          Manage service accounts
  eval        Manage evals
  selector    Manage selectors
  model-info  Manage model info.
  user        Manage users
  chat        Command line chatbot
```
