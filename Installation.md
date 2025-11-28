# Installation Guide

## Supported Operating Systems

- Ubuntu 22.04
- Ubuntu 24.04

## Prerequisites

- .NET 8.0 SDK or Runtime
- PHP 8.3\n- Nginx
- Linux or Docker-compatible environment
- Ports open for connections (default: 11001 for server, 11002 for web dashboard)
- Port open for UDP connections (default: 11003 for voice chat)

## Quick Installation

Run the automated install script:
```bash
bash <(curl -s https://raw.githubusercontent.com/VoidbornGames/Ultimate_C_Sharp_Server/main/install.sh)
```
## Manual Installation

### 1. Install Dependencies

```bash
sudo apt update
sudo apt install nginx php8.3 php8.3-fpm dotnet-sdk-8.0
```
### 2. Clone Repository
```bash
git clone https://github.com/VoidbornGames/Ultimate_C_Sharp_Server.git
cd Ultimate_C_Sharp_Server
```

### 3. Build and Run
```bash
dotnet build
dotnet Server.dll 11001 11002 11003 11004
```
## Docker Installation
```bash
docker build -t ultimateserver .
docker run -p 11001:11001 -p 11002:11002 -p 11003:11003/udp -p 11002:11004 ultimateserver

```
## Verification
After installation, access the dashboard at:
```
http://your-server-ip:11002
```

Default credentials:
- Username: `admin`
- Password: `admin123`