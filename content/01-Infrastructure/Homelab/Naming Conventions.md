---
title: Naming Conventions
---
## Overview
All device hostnames in my homelab follow a certain pattern, depending on usage and coolness of the name. 

## Name Inspirations
Hostnames are inspired by (greek) mythology, with the goal of keeping this mythology theme as well as the name fitting the purpose of a specific device

## Hostnames

| Hostname   | Device      | Role                   | Name Origin                          |
| ---------- | ----------- | ---------------------- | ------------------------------------ |
| archonlite | RPI5        | Main Home Server       | See **archon**, variation with -lite |
| archon     | Thinkcentre | Main Linux Workstation | Ruler, Leader                        |
| atlas      | RPI4        | NAS Server             | Titan holding up the heavens         |
| aegis      | RPI3        | VPN Server             | Shield                               |

This whole scheme follows a certain hierarchy within the homelab, where *archon* is the main device controlling *archonlite*, which is in itself also a controller for everything else:

```mermaid
flowchart TD
	A(archon)
	A ==> B(archonlite)
	B ==> C(atlas)
	B ==> D(aegis)
```