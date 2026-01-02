# NAS Media Server Stack (Jellyfin + Arrs)

This repository provides a comprehensive, production-ready Docker Compose stack for setting up a powerful and automated media server on virtually any NAS machine. It features automated media management, optional hardware-accelerated transcoding, and full VPN isolation for relevant services.

This guide was originally developed for a UGREEN DXP4800 (Intel N100), but the principles and configuration are generalized to work on a wide range of NAS devices (Synology, QNAP, TrueNAS, etc.) or any server running Docker.

> **Disclaimer:** This stack is designed for managing legally owned media. We do not condone or support the use of these tools for copyright infringement.

## 🚀 Architecture Overview

This stack is architecturally designed for security, efficiency, and performance. Services are split into two groups: those that run within a VPN tunnel for privacy, and those that are directly accessible on your local network.

```mermaid
graph TD
    subgraph "Your Local Network"
        direction LR;
        Jellyfin["Jellyfin<br/>(Media Server)<br/>:8096"];
        Jellyseerr["Jellyseerr<br/>(Requests)<br/>:5055"];
        Duplicati["Duplicati<br/>(Backups)<br/>:8200"];
        Unmanic["Unmanic<br/>(Optimizer)<br/>:8888"];
    end

    subgraph "VPN Tunnel (Gluetun)"
        direction LR;
        qbittorrent["qBittorrent<br/>(Downloader)<br/>:8080"];
        Sonarr["Sonarr<br/>(TV)<br/>:8989"];
        Radarr["Radarr<br/>(Movies)<br/>:7878"];
        Prowlarr["Prowlarr<br/>(Indexers)<br/>:9696"];
        Bazarr["Bazarr<br/>(Subtitles)<br/>:6767"];
        Byparr["Byparr<br/>(Solver)"];
    end

    User([User]) -- "Accesses" --> Jellyfin
    User -- "Requests Media" --> Jellyseerr

    Jellyseerr -- "Monitors" --> Jellyfin
    Jellyseerr -- "Sends Requests To" --> Sonarr
    Jellyseerr -- "Sends Requests To" --> Radarr

    Sonarr -- "Searches via" --> Prowlarr
    Radarr -- "Searches via" --> Prowlarr

    Prowlarr -- "Gets results from<br/>configured indexers" --> Sonarr
    Prowlarr -- "Gets results from<br/>configured indexers" --> Radarr
    Prowlarr -- "Uses (optional)" --> Byparr

    Sonarr -- "Sends to download" --> qbittorrent
    Radarr -- "Sends to download" --> qbittorrent

    qbittorrent -- "Places completed files in" --> media_folder[(/data/media)]
    Jellyfin -- "Scans for media" --> media_folder
    Unmanic -- "Optimizes media in" --> media_folder
```

## 🛠️ Prerequisites

Before you begin, ensure you have the following sorted out.

### 1. Folder Structure

This stack relies on a specific directory structure to enable "atomic moves" (instantaneous, space-efficient file moves via hardlinks). On your NAS, create a root data directory and the following subdirectories:

```
/path/to/your/data/
├── config/       # For all application configuration files
├── media/
│   ├── movies/
│   ├── music/
│   ├── tv/
│   └── ...
└── torrents/       # For active downloads
```

**Important:** The `torrents` and `media` folders **must** be on the same logical volume/filesystem for atomic moves to work. Update the `ROOT_DATA_DIR` variable in your `.env` file to point to `/path/to/your/data`.

### 2. PUID & PGID

You need to find the User ID (`PUID`) and Group ID (`PGID`) of the user account that owns your media files. This ensures the Docker containers have the correct permissions.

Connect to your NAS via SSH and run the `id` command:

```bash
id your_username
```

You will see an output like `uid=1026(your_username) gid=100(users)`. In this case, your `PUID` is `1026` and `PGID` is `100`. The default is often `1000` for both.

### 3. VPN Service

You need a VPN provider that is compatible with [Gluetun](https://gluetun.github.io/gluetun/). This stack is pre-configured for ProtonVPN with WireGuard, but can be adapted. Check the Gluetun documentation for a list of supported providers and their specific settings. You will need your provider's credentials (e.g., a WireGuard private key or OpenVPN username/password).

## ⚙️ Environment Variables (.env)

All user-specific configuration is managed through an `.env` file. Create this file by copying the provided example:

```bash
cp .env.example .env
```

Then, edit `.env` and fill in the values:

| Variable                        | Description                                                                             | Example                          |
| ------------------------------- | --------------------------------------------------------------------------------------- | -------------------------------- |
| `PUID`                          | Your user ID for file permissions.                                                      | `1000`                           |
| `PGID`                          | Your group ID for file permissions.                                                     | `1000`                           |
| `TZ`                            | Your local timezone to ensure correct timestamps.                                       | `America/New_York`               |
| `ROOT_DATA_DIR`                 | **Critical:** The absolute path to the data directory you created in the prerequisites. | `/volume1/data`                  |
| `VPN_SERVICE_PROVIDER`          | Your VPN provider name (must match Gluetun's list).                                     | `protonvpn`                      |
| `WIREGUARD_PRIVATE_KEY`         | Your WireGuard private key. Not needed for OpenVPN.                                     | `your_private_key_here`          |
| `VPN_COUNTRY`                   | The country for the VPN server connection.                                              | `Switzerland`                    |
| `DUPLICATI_ENCRYPTION_KEY`      | A strong, unique password to encrypt your backups. **CRITICAL: Save this in a password manager! If you lose this key, you will be permanently locked out of your backups.** Use a generator like `pwgen` to create one. | `generate_a_random_string`       |
| `DUPLICATI_WEBSERVICE_PASSWORD` | A password to protect the Duplicati web interface.                                      | `generate_another_random_string` |

## 🚀 Deployment

### Option 1: Using Docker Compose (Recommended)

1.  SSH into your NAS or open a terminal on your server.
2.  Navigate to the directory where you cloned this repository.
3.  Ensure your `.env` file is correctly configured.
4.  Run the stack in detached mode:
    ```bash
    docker-compose up -d
    ```

### Option 2: Using Portainer Stacks

1.  In Portainer, navigate to **Stacks**.
2.  Click **Add stack**.
3.  Give the stack a name (e.g., `media-stack`).
4.  In the **Web editor**, paste the entire content of the `docker-compose.yml` file.
5.  In the **Environment variables** section, click **Advanced mode**.
6.  Paste the entire content of your `.env` file into the text area.
7.  Click **Deploy the stack**.

## 🔌 Post-Installation Setup

After deploying the stack, you need to configure the applications to work together.

### 1. Hardware Transcoding (Jellyfin & Unmanic)

If your NAS has an Intel CPU with Quick Sync Video (QSV), you can use it for hardware-accelerated transcoding, which dramatically improves performance. This stack automatically passes the required device (`/dev/dri`) to the Jellyfin and Unmanic containers.

To enable it in Jellyfin:

1.  Open the Jellyfin dashboard (`http://<your-nas-ip>:8096`).
2.  Navigate to **Playback** -> **Transcoding**.
3.  Under **Hardware Acceleration**, select **Intel QuickSync (QSV)**.
4.  Check all the boxes for codecs like H.264, HEVC, etc.
5.  Save your changes.

### 2. Application Communication

All services inside the VPN "bubble" can communicate with each other using their container name as the hostname.

- **Prowlarr (`http://<your-nas-ip>:9696`):**

  - **Add Indexers:** First, add your preferred indexers here.
  - **Setup Byparr (Optional):** If an indexer uses Cloudflare protection, you can use Byparr to solve challenges. In Prowlarr, go to **Settings** -> **Indexers** -> **Add a FlareSolverr proxy**. Set the URL to `http://byparr:8181`. When adding the specific indexer, select this proxy under the "Advanced" settings.

- **Sonarr & Radarr (`...:8989` / `...:7878`):**

  - **Add Indexer Source:** In Sonarr/Radarr, go to **Settings** -> **Indexers** -> **Add Indexer** -> **Prowlarr**. The server address will be `http://prowlarr:9696`.
  - **Add Download Client:** Go to **Settings** -> **Download Clients** -> **Add Client** -> **qBittorrent**. The server address will be `http://qbittorrent:8080`.
  - **Setup Root Folders:** Define your media root folders (e.g., `/data/media/tv` for Sonarr) so the services know where to place organized media.

- **Bazarr (`http://<your-nas-ip>:6767`):**
    - Bazarr automatically manages and downloads subtitles for your media.
    - In the Bazarr UI, navigate to **Settings** -> **Sonarr & Radarr**.
    - **Connect to Sonarr:** Enable the connection and set the Sonarr Host to `http://sonarr:8989`. You will need to find your Sonarr API key in the Sonarr UI under **Settings** -> **General**.
    - **Connect to Radarr:** Enable the connection and set the Radarr Host to `http://radarr:7878`. You will need to find your Radarr API key in the Radarr UI under **Settings** -> **General**.
    - Since Bazarr is in the same Docker network as Sonarr and Radarr, you can use their service names as hostnames.

- **Jellyseerr (`http://<your-nas-ip>:5055`):**
  - During the setup wizard, connect Jellyseerr to your other services.
  - **Jellyfin:** Use your NAS IP address (e.g., `http://192.168.1.10:8096`).
  - **Sonarr/Radarr:** Use your NAS IP address and the corresponding ports (e.g., `http://192.168.1.10:8989`). **Do not use localhost**, as Jellyseerr is outside the VPN network.

### 3. Backup Configuration (Duplicati + Google Drive)

It's crucial to back up your application configurations. This stack is set up to make this easy.

> **⚠️ CRITICAL WARNING**
> The `DUPLICATI_ENCRYPTION_KEY` you set in your `.env` file is the only way to decrypt your backups. **If you lose this key, your backups are worthless.** Save it securely in a password manager immediately.

1.  Open Duplicati (`http://<your-nas-ip>:8200`) and set your web UI password.
2.  Click **Add backup** -> **Configure a new backup**.
3.  **General:** Give the backup a name (e.g., "Docker Configs") and set the encryption key (this should match `DUPLICATI_ENCRYPTION_KEY` in your `.env` file).
4.  **Destination:**
    - **Storage Type:** Select `Google Drive`.
    - **Path:** Choose a folder in your Google Drive.
    - Follow the steps to authorize Duplicati with your Google account.
5.  **Source Data:**
    - The container is configured so that the `/source` directory inside the container points to your main `config` folder on the NAS.
    - Simply select the `/source` directory.
6.  **Schedule:** Set a schedule that works for you (e.g., daily).
7.  Save the backup job. It will run automatically.
