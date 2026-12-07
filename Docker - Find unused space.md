---
tags: [docker, disk-space, cleanup]
---
# Docker: find what's unused

## How to spot unused Docker stuff
- Run `docker system df -v`. In the **images** list, a `CONTAINERS` count of `0` means no container uses that image. In the **volumes** list, a `LINKS` count of `0` means the volume isn't attached to any container.
- Run `docker ps -a`. Containers with a status of `Exited` or `Created` aren't running.
- Run `docker volume ls -f dangling=true` to list volumes that aren't attached to anything.
- `docker system df` gives you the totals, and its `RECLAIMABLE` column shows what you could free.

## Cleanup
- `docker image prune -a` removes unused images. They can be downloaded again.
- `docker container prune` removes stopped containers.
- `docker volume prune -a` removes unused volumes. **It deletes the data in them for good**, so check what's inside first.

> Docker data lives in `/var/lib/docker`.
