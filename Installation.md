# Installation Guide

## Supported Operating Systems
- Ubuntu 22.04
- Ubuntu 24.04

## Prerequisites
- .NET 8.0 SDK or Runtime
- PHP 8.3
- Nginx
- Linux or Docker-compatible environment
- Ports open for connections (default: `11001` for server, `11002` for web dashboard)
- Port open for UDP connections (default: `11003` for voice chat)
- Port open for SFTP connections (default: `11004` for SFTP)

## Quick Installation
Run the automated install script:
```bash
bash <(curl -s https://raw.githubusercontent.com/VoidbornGames/Ultimate_C_Sharp_Server/main/install.sh)