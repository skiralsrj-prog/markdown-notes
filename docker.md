# Docker Cheatsheet

## Images

```bash
docker build -t name .     # build
docker images              # list images
docker rmi <id>            # remove image
```

## Containers

```bash
docker run -d -p 8080:80 name    # run
docker ps                         # list running
docker stop <id>                  # stop
docker exec -it <id> bash         # shell in
```

## Compose

```bash
docker compose up -d       # start
docker compose down        # stop
docker compose logs -f     # follow logs
```
