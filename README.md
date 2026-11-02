# Wi-Fi Ad Blocker: Pi-hole with Jellyfin

A guide to installing and configuring Pi-hole on a Raspberry Pi 4 (2GB) that already runs Jellyfin. It documents the setup, challenges, and tips for running a network-wide ad blocker while keeping Jellyfin working smoothly.

**Operating system:** Raspberry Pi OS (32-bit)

## Before you start

This guide assumes your Raspberry Pi is already set up, connected to Wi-Fi or Ethernet, and has a user, password, and IP address created with Raspberry Pi Imager.

## 1. Connect to the Raspberry Pi

On Windows, use PowerShell, CMD, or PuTTY. Replace the example username and address with your own:

```bash
ssh usernamepi@yourpi.ip.address
```

## 2. Update the system

```bash
sudo apt update && sudo apt upgrade -y
```

## 3. Install Pi-hole

```bash
curl -sSL https://install.pi-hole.net | bash
```

In the installer:

- Press Enter through the prompts.
- If you have not set a static IP yet, create one when prompted.
- Select your network interface (Wi-Fi or Ethernet).
- Choose Cloudflare as the upstream DNS provider.
- Select **Yes** to block ads and **Yes** to hide domains and clients.

## 4. Set the Pi-hole admin password

```bash
sudo pihole setpassword
```

## 5. Change your Wi-Fi router's DNS settings

- Set the primary DNS to your Pi-hole's IP (for example, `192.168.1.96`).
- Set the secondary DNS to `1.1.1.1` or `8.8.8.8`.
- Reboot your Wi-Fi router for the changes to take effect.

## 6. Verify the setup

Open the Pi-hole admin panel at `http://yourpi.ip.address/admin`. Check the dashboard for traffic queries; if they appear, Pi-hole is actively filtering your network.

## Notes and tips

- Pi-hole will now block ads across your entire network.
- To whitelist or blacklist domains, use the admin panel.
- Make sure Jellyfin's port (default `8096`) is not blocked by Pi-hole or any custom rules.
