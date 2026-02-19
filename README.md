Chillio Adapter Installer
#  Bridges any Stremio addon to the ChillLink Protocol
#  for use with the Chillio app — with local HTTPS via Caddy
#
#  What this installs:
#    - Node.js 20
#    - Chillio Adapter (translates Stremio → ChillLink Protocol)
#    - Caddy with Cloudflare DNS-Challenge SSL (no open ports needed)
#
#  Supported OS: Ubuntu 22.04/24.04, Debian 11/12, Proxmox
#  Run as:       sudo bash install-chillio-adapter.sh
#
#  How it works:
#    Your Stremio addon runs locally (e.g. http://localhost:7000)
#    Caddy gives it a valid HTTPS certificate via Cloudflare DNS
#    The domain points to your local IP — only reachable on your LAN
#    Chillio app connects to https://your.domain.com from your home network
#
#  Requirements:
#    - A domain managed on Cloudflare
#    - Cloudflare API Token: dash.cloudflare.com/profile/api-tokens
#      Permission: Zone → DNS → Edit (for your domain only)
#    - DNS A-record pointing to your local server IP (Proxy: OFF)
