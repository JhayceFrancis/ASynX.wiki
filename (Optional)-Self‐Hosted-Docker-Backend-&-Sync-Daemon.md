# Docker Container (Optional)
# Windows app and browser extensions would work even without remote docker container. 

# Features and Why its essential to have:
* Deploying ASynX via Docker ensures the headless sync daemon runs securely in an isolated environment ensuring scheduled syncronisation and scrobble occurs even on offline client, Windows app. 
* This acts as the background server your Windows client will communicate with.
* Your data will be remotely cloud secure and zero downtime. 
Note: To implement encryption during transport between client and server via SSL/TSL, you would need to bring your own certificate. Your data and  your credentials such as API tokens will be encrypted locally within the backend database.

=======

## 1. Environment Configuration (`docker-compose.yml`)

Create a new directory on your host server for your ASynX data, and create a `docker-compose.yml` file containing the following enterprise-grade configuration:

```yaml
services:
  asynx-daemon:
    container_name: asynx-backend
    image: ghcr.io/jhaycefrancis/asynx:latest
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - PORT=3000
      - HOST=0.0.0.0
      - APP_URL=[https://sync.yourdomain.com](https://sync.yourdomain.com)
      - DATA_DIR=/app/data
      - REMOTE_SYNC_API_KEY=your_secure_random_string
      - GEMINI_API_KEY=your_optional_gemini_key
    volumes:
      - ./asynx-data:/app/data