<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0c2231,100:10405a&text=Wi-Fi%20Ad%20Blocker&fontColor=f2fbff&fontSize=46&fontAlignY=36&desc=Pi-hole%20on%20a%20Raspberry%20Pi%204%20that%20also%20runs%20Jellyfin&descSize=17&descAlignY=57" width="100%" alt="Wi-Fi Ad Blocker: Pi-hole on a Raspberry Pi 4 that also runs Jellyfin">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-4%20(2GB)-63cdf5?style=for-the-badge&logo=raspberrypi&logoColor=white&labelColor=0c2231" alt="Raspberry Pi 4, 2 GB">
  <img src="https://img.shields.io/badge/Pi--hole-ad%20blocker-63cdf5?style=for-the-badge&logo=pihole&logoColor=white&labelColor=0c2231" alt="Pi-hole">
  <img src="https://img.shields.io/badge/Jellyfin-keeps%20working-63cdf5?style=for-the-badge&logo=jellyfin&logoColor=white&labelColor=0c2231" alt="Jellyfin keeps working">
  <img src="https://img.shields.io/badge/Raspberry%20Pi%20OS-32--bit-63cdf5?style=for-the-badge&logo=raspberrypi&logoColor=white&labelColor=0c2231" alt="Raspberry Pi OS 32-bit">
</p>

<p align="center">
  <a href="#how"><img src="https://img.shields.io/badge/How%20it%20works-10405a?style=for-the-badge" alt="How it works"></a>
  <a href="#steps"><img src="https://img.shields.io/badge/Step%20by%20step-10405a?style=for-the-badge" alt="Step by step"></a>
  <a href="#tips"><img src="https://img.shields.io/badge/Tips-10405a?style=for-the-badge" alt="Tips"></a>
</p>

A step-by-step guide to block ads on **every device on your Wi-Fi** with Pi-hole, on a Raspberry Pi 4 (2 GB) that already runs Jellyfin. It also shows how to keep Jellyfin working while Pi-hole runs next to it.

<a id="how"></a>

## 🧭 How it works

```mermaid
flowchart LR
    D["<b>Your devices</b><br/>phone, TV, laptop"]
    R["<b>Wi-Fi router</b><br/>DNS points to the Pi"]
    P["<b>Raspberry Pi 4</b><br/>Pi-hole + Jellyfin"]
    I["<b>Internet</b><br/>Cloudflare DNS"]

    D --> R --> P
    P -->|normal sites| I
    P -.->|ads blocked| X["blocked"]

    classDef main fill:#10405a,stroke:#63cdf5,color:#f2fbff,stroke-width:2px
    classDef side fill:#0c2231,stroke:#3f93b8,color:#e2f2fa,stroke-width:1.5px
    class P main
    class D,R,I,X side
```

Your router sends every "where is this website?" question to the Pi. Pi-hole answers normal sites and says no to ad sites, so ads never load.

> [!NOTE]
> **Before you start:** your Raspberry Pi is already set up with Raspberry Pi Imager (user, password and network), and it is on your Wi-Fi or plugged in with a cable.

<a id="steps"></a>

## 🛠️ Step by step

### 1. Connect to the Pi

On Windows, open PowerShell, CMD or PuTTY. Put in your own user name and the Pi's address:

```bash
ssh usernamepi@yourpi.ip.address
```

### 2. Update the system

```bash
sudo apt update && sudo apt upgrade -y
```

### 3. Install Pi-hole

```bash
curl -sSL https://install.pi-hole.net | bash
```

In the installer:

- Press Enter through the first screens.
- No fixed (static) IP address yet? Make one when it asks.
- Pick your network: Wi-Fi or cable (Ethernet).
- Pick **Cloudflare** as the upstream DNS.
- Pick **Yes** to block ads, and **Yes** to hide domains and clients.

### 4. Set the Pi-hole admin password

```bash
sudo pihole setpassword
```

### 5. Point your router to the Pi

In your Wi-Fi router's settings:

| Setting | Put in |
|:--|:--|
| Primary DNS | Your Pi's IP address, for example `192.168.1.100` |
| Secondary DNS | `1.1.1.1` or `8.8.8.8` |

Then restart the router.

### 6. Check that it works

Open `http://yourpi.ip.address/admin` in your browser. If the dashboard shows queries coming in, Pi-hole is blocking ads for your whole network. ✅

<a id="tips"></a>

## 💡 Tips

- Pi-hole now blocks ads on every device on your network.
- To allow or block a website yourself, use the allow and block lists in the admin page.
- Make sure Jellyfin's port (`8096` by default) is not blocked by Pi-hole or by your own rules.

<br>

<p align="center">
  Written by Keagan · <a href="https://github.com/keaganfrr-03">more projects</a>
</p>
