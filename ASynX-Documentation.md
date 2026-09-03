# 🚀 Installation & Deployment
---
ASynX is built for multiple deployment methods depending on your tracking needs:

## 1. Windows Desktop App (Electron)
- **Installer**: Download the `.exe` from [GitHub Releases](https://github.com/asynx/releases).
  [Read more: Windows App Release Installation](https://github.com/JhayceFrancis/ASynX/wiki/Windows-App-Release-Installation)
- **Microsoft Store**: (Coming Soon)
- **Build From Source**:
  ```bash
  git clone https://github.com/asynx/asynx.git
  npm ci
  npm run make
  ```
  [Jump to: Build Installer from Source](https://github.com/JhayceFrancis/ASynX/wiki/Build-Installer-from-Source)

---

## 2. Docker Daemon (Headless Syncing)
Keep your Webhooks processing 24/7 without keeping your PC running. **Refer to ```.env.example``` for detailed docker-compose.yml template.**
```yaml
version: '3.8'
services:
  asynx-backend:
    image: asynx/backend:latest
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - JWT_SECRET=your_secure_secret
    volumes:
      - ./data:/app/data
    restart: unless-stopped
```
   [Read more: 'Self‐Hosted Docker Backend & Sync Daemon (Optional)']('https://github.com/JhayceFrancis/ASynX/wiki/Self%E2%80%90Hosted-Docker-Backend-&-Sync-Daemon-(Optional)')

---

## 3. Browser Extension Plugin
Intercept video streams on Crunchyroll, Netflix, and HiDive directly from the web and route them to ASynX.
- Go to our **GitHub Releases** page and download `asynx-browser-extension.zip`.
- Extract it, go to `chrome://extensions` in Chromium browsers, enable **Developer Mode**, and **Load Unpacked**.
- Click the plugin icon, enter your Docker/Desktop API Key, and enable **IDP Auto-Sync**.

---
---
