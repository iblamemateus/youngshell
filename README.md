<div align="center">

<img src="https://github.com/iblamemateus/youngshell/blob/main/logo.png" alt="YoungShell logo" width="560" />

# YoungShell ⚡

Lightweight CLI reverse shell payload generator with an integrated TCP listener.

</div>

## Overview

YoungShell is a compact Ruby CLI tool for generating reverse shell payloads and handling incoming TCP sessions in authorized lab environments.

- **Platforms:** Ruby, Python, Perl, Go, Bash, Lua and PowerShell (with platform-aware shell handling where applicable)
- **Listener:** Threaded TCP server with `TCP_NODELAY`, `Mutex`-guarded output, and `Ctrl+C` handling

## Installation

Requirements:

- Ruby 3.x
- Git
- Internet access (for cloning)

```bash
git clone https://github.com/iblamemateus/youngshell.git
cd youngshell
ruby youngshell.rb --help
```

Example workflow:

```bash
ruby youngshell.rb --list
ruby youngshell.rb -i 192.0.2.10 -P 4444 -p python -l
```

## Screenshot

![YoungShell session screenshot](https://github.com/iblamemateus/youngshell/blob/main/example.png)

## Disclaimer

The author is not responsible for any misuse of this tool. You are solely responsible for your actions and any resulting consequences.
