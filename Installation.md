# Installation Guide

This guide will walk you through installing UltimateServer on your system.

## System Requirements

- Operating System: Ubuntu 22.04 or Ubuntu 24.04
- .NET 8.0 SDK or Runtime
- PHP 8.3
- Nginx
- Docker (optional, but recommended)

## Prerequisites

Before installing UltimateServer, ensure you have the following:

- Sufficient disk space for server files and any media content
- Open ports for connections (default: 11001 for server, 11002 for web dashboard)
- Open UDP port for voice chat (default: 11003)
- Appropriate permissions to install software

## Installation Steps

### Method 1: Automated Installation Script

The easiest way to install UltimateServer is using the automated installation script:

```bash
bash <(curl -s https://raw.githubusercontent.com/VoidbornGames/Ultimate_C_Sharp_Server/main/install.sh)