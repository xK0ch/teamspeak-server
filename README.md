# TeamSpeak server

A Docker Compose setup for the TeamSpeak 6 server of MLTSF. For the options of the image, see [its documentation](https://hub.docker.com/r/teamspeaksystems/teamspeak6-server).

## Configuration

Create these secret text credentials in Jenkins:

| Credential | Content |
| ---------- | ------- |
| `TEAMSPEAK_HOST_USER` | Linux user on the host that owns the data folder |
| `TEAMSPEAK_QUERY_ADMIN_PASSWORD` | Password of the `serveradmin` query account |

The server keeps its data in `/home/<HOST_USER>/teamspeak` on the host.

## Deployment

The Jenkins job deploys the server. It runs every night at about 4:00 and on every manual start.

1. The job pulls the newest image.
2. The job recreates the container with `docker compose up -d --force-recreate`.
3. The job removes unused images.

Forward these ports from the router to the host:

- `9987/udp`
- `30033/tcp`

## Decisions

**Restart every night.** The job recreates the container even if the image did not change. So the server restarts every night.

**Shared network with the status service.** The container joins the external network `status-net`. The status service reads the player count there through the HTTP query on port 10080. Create the network before the first start with `docker network create status-net`.
