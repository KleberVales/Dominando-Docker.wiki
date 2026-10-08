# Docker

**Remove the existing container**

```bash
docker rm -f container_name
```




# Application with file docker-compose.yml

**Start the services defined in the docker-compose.yml file.**

```bash
docker compose up
```

**Run in the background (detached mode): Free up the terminal while the containers continue running.**

```bash
docker compose up -d
```

**Forcing image rebuilding: Useful when you change the Dockerfile or the project's source code.**

```bash
docker compose up --build
```

**To stop and remove containers: Stop the containers and remove the networks created by Compose.**

```bash
docker compose down
```

**To stop, also remove the volumes (saved data):**

```bash
docker compose down -v
```

View the service logs:

```bash
docker compose logs -f
```

**Check the status of active containers**

```bash
docker compose ps
```
