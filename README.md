# Bash Configuration

Personal `.bashrc` and `.bash_aliases` configuration files for Bash.

## Prerequisites

- [Bash](https://www.gnu.org/software/bash/)

## Setup

Download `.bashrc` and `.bash_aliases` directly into your home directory:

```bash
cd ~
curl -fLO https://raw.githubusercontent.com/Q-Arc/bash_alias/blob/main/.bash_aliases
curl -fLO https://raw.githubusercontent.com/Q-Arc/bash_alias/blob/main/.bashrc
```

*(Back up any existing `~/.bashrc` or `~/.bash_aliases` files first, as `-O` will overwrite them.)*

## Usage

Apply the changes to your current shell session (or open a new terminal):

```bash
source ~/.bashrc
```

Created and tested on Ubuntu 26.04 LTS
