# VPN-Sharing Proxy Server

Share your Mac's VPN connection with other devices on the network via HTTP and SOCKS5 proxies running in Docker.

## Quick Start

```bash
docker compose up -d
```

To stop:

```bash
docker compose down
```

## Proxy Endpoints

| Protocol         | Host            | Port   |
| ---------------- | --------------- | ------ |
| HTTP/HTTPS Proxy | `192.168.0.106` | `3128` |
| SOCKS5 Proxy     | `192.168.0.106` | `1080` |

> Replace `192.168.0.106` with your Mac's current LAN IP if it changes. Find it with `ipconfig getifaddr en0`.

## Connecting Devices

### iOS / iPadOS

1. **Settings > Wi-Fi** > tap the (i) on your network.
2. Scroll to **HTTP Proxy** > select **Manual**.
3. Set **Server** to `192.168.0.106`, **Port** to `3128`.

### Android

1. **Settings > Wi-Fi** > long-press your network > **Modify network**.
2. Expand **Advanced options** > set **Proxy** to **Manual**.
3. Set **Proxy hostname** to `192.168.0.106`, **Proxy port** to `3128`.

### macOS

1. **System Settings > Network > Wi-Fi > Details > Proxies**.
2. Enable **Web Proxy (HTTP)** and **Secure Web Proxy (HTTPS)**.
3. Set both to `192.168.0.106` port `3128`.

For SOCKS5: enable **SOCKS Proxy** and set to `192.168.0.106` port `1080`.

### Windows

1. **Settings > Network & Internet > Proxy**.
2. Enable **Use a proxy server**.
3. Set **Address** to `192.168.0.106`, **Port** to `3128`.

### Command Line (curl, wget, etc.)

```bash
# HTTP proxy
export http_proxy=http://192.168.0.106:3128
export https_proxy=http://192.168.0.106:3128

# SOCKS5 proxy
curl --socks5 192.168.0.106:1080 https://example.com
```

## Prerequisites

- Docker Desktop for Mac must be running.
- VPN must be active on the host Mac -- the proxies route traffic through whatever network the host uses.
- If the macOS firewall is enabled, make sure Docker is allowed to accept incoming connections, or explicitly allow ports `3128` and `1080`.

## Logs

```bash
# SOCKS5 logs (stdout)
docker compose logs -f socks5

# Squid access log (inside container)
docker exec vpn-http-proxy tail -f /var/log/squid/access.log
```
