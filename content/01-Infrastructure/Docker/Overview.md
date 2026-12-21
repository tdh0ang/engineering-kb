---
title: Overview
---
## Service Deployment
Docker is quite easy to install and easy to understand. This proves especially valuable for deploying services on your server. 

## Docker Compose
Docker Compose also facilitates deployment of several containers at once, for those with this need, but also nice for configs, since its simply a yaml, where we can specify flags and settings. 

Bring up with:
```bash
docker compose up -d
```

Stop with:
```bash
docker compose down
```

Example yaml:
```yaml
services:
  filebrowser:
    volumes:
      - /:/srv
      - /srv/docker/apps/filebrowser/db:/database
      - /srv/docker/apps/filebrowser/config:/config
    ports:
      - 8080:80
    image: filebrowser/filebrowser
    user: 1000:1000
    restart: unless-stopped
    networks:
      - proxy
networks:
  proxy:
    external: true
```

## Management
Sometimes its easier to have a GUI to manage things. This is the case for docker as well, since with many containers docker ps might be too overwhelming. 

This is why we have [[/01-infrastructure/homelab/services#main-services|Portainer]] and Dockge. Both being services that show your current running/stopped/exited services and lets you start/stop and manage them overall. 

I got to love Dockge since it lets you edit the compose file directly in the GUI, as well as translate docker run commands into a yaml right on the web interface. 