While the ASynX Windows desktop application and browser extensions are fully functional as standalone clients without a remote backend, deploying the optional Docker container unlocks powerful continuous synchronisation capabilities.

### Key Features & Essential Benefits

* **Headless Background Synchronisation:** Deploying ASynX via Docker ensures the sync daemon runs securely in an isolated environment. This guarantees that scheduled synchronisation and scrobbling occur continuously—even when your Windows client is offline or closed.
* **Centralised Hub:** The container acts as the primary background server that your Windows client communicates with, ensuring all data remains synced across multiple devices.
* **Cloud Security & Zero Downtime:** Your data remains remotely secure with high availability.
* **Local Encryption:** Your data and sensitive credentials (such as API tokens) are encrypted locally within the backend database.

> **Security Note (Transport Encryption):** To implement encryption during transport between the client and the server via SSL/TLS, you will need to provision and configure your own reverse proxy and SSL certificates (e.g., using Caddy, Nginx, or Cloudflare Tunnels).

---

### 1. Environment Configuration (`docker-compose.yml`)

Create a new directory on your host server for your ASynX data, and create a `docker-compose.yml` file containing the following enterprise-grade configuration:

```yaml
services:
  asynx-daemon:
    container_name: asynx-backend
    image: ghcr.io/jhaycefrancis/asynx:latest
    restart: unless-stopped
    ports:
      - "3000:3000"
    env_file:
      - .env
    volumes:
      - ./asynx-data:/app/data
```

**Configuration Breakdown & Rationale:**
* **`restart: unless-stopped`**: Instructs the Docker engine to automatically restart the container upon a crash or host machine reboot, guaranteeing high availability for background synchronisation tasks.
* **`ports: ["3000:3000"]`**: The first value is the external port exposed to your host network; the second value is the internal port the Node.js Express server listens on.
* **`HOST=0.0.0.0`**: Binds the web server to all network interfaces. Without this, the container would only accept requests from within itself (localhost), blocking your Windows app from connecting.
* **`DATA_DIR=/app/data`**: Explicitly defines the directory inside the container for the encrypted database file.
* **`REMOTE_SYNC_API_KEY`**: A vital security implementation. This acts as the master authentication token preventing unauthorised clients or external actors from triggering synchronisation endpoints.
* **`volumes: ["./asynx-data:/app/data"]`**: Mounts a persistent folder on your host machine (`./asynx-data`) to the internal container directory. If the container is destroyed or updated, your database and settings remain securely intact on your host drive.

---

### 2. Environment Configuration (`.env`):
```yaml
environment:
  - PORT=3000
  - HOST=0.0.0.0
  - REMOTE_SYNC_API_KEY=your_secure_random_key_here
  - GEMINI_API_KEY=your_optional_gemini_key
  # Optional initial credentials
  - ANILIST_ACCESS_TOKEN=
  - SIMKL_CLIENT_ID=
  - MAL_CLIENT_ID=
```

### 2.1. Environment Variables (`.env.example`)

| Variable | Description | Default |
| :--- | :--- | :--- |
| `PORT` | Web server listening port | `3000` |
| `HOST` | Bind address for Express server | `0.0.0.0` |
| `APP_URL` | Base URL used for generating webhooks | `http://localhost:3000` |
| `DATA_DIR` | Custom directory for encrypted DB file | Project root / userData |
| `REMOTE_SYNC_API_KEY` | API Key required for remote sync server endpoints | Auto-generated |
| `GEMINI_API_KEY` | Optional key for AI-assisted conflict resolution | None |
| `SSL_KEY_PATH` / `SSL_CERT_PATH` | Path to TLS private key / certificate for HTTPS | None |

---

### 3. Booting the Server

Execute the following commands in your terminal within the directory containing your `docker-compose.yml` file:

```bash
# 1. Boot the container in detached mode
docker-compose up -d

# 2. Monitor the startup logs
docker logs -f asynx-backend
```

**Command Rationale:**
* **`up -d`**: The `-d` flag ("detached mode") runs the container entirely in the background, keeping your current terminal session free for other administrative commands.
* **`logs -f`**: The `-f` flag ("follow") attaches to the container's output stream, allowing you to watch the real-time console logs and verify the Express server has successfully booted and bound to the assigned port. Press `Ctrl + C` to exit the log stream.

### 4. Connecting the Windows App to the Daemon

Once your self-hosted backend is active, link your installed desktop client:

1. Launch the **ASynX** Windows application.
2. Navigate to the **Settings** or **Daemon Configuration** panel.
3. Input the IP address or domain of your self-hosted Docker container (e.g., `http://192.168.x.x:3000` or `https://sync.yourdomain.com`).
4. Enter the exact authentication string you defined for the `REMOTE_SYNC_API_KEY` in your environment variables. This securely authorises the Windows UI to manage your remote daemon.
