# Unraid Docker Templates

Unraid Community Applications template repository for [Practice Makes](https://github.com/practicemakes) Docker containers.

## Available Templates

| Template | Description |
|----------|-------------|
| [Health Monitor Docker](health-monitor-docker.xml) | Monitors Plex server health with heartbeat pings, speedtest scheduling, and WebSocket real-time updates |

## Adding This Template Repository to Unraid

1. Open the Unraid web UI
2. Navigate to **Docker** tab
3. Scroll to the bottom and click **Template Repositories**
4. Add the following URL:
   ```
   https://github.com/practicemakes/unraid-docker-templates
   ```
5. Click **Save**
6. The templates will now appear when clicking **Add Container**

## Repository Structure

```
unraid-docker-templates/
  health-monitor-docker.xml   # Template for Health Monitor Docker
  images/                     # Container icon PNGs
  CLAUDE.md                   # AI assistant context
  README.md                   # This file
```
