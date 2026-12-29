# Containerizing the vProfile Application with Docker

A small project from my Docker and containerization learning. I had earlier set up vProfile, a multi-tier Java web application, manually on Vagrant VMs. Here I run the same stack as containers using Dockerfiles and Docker Compose.

## Project structure

```
docker_app/
├── README.md
├── screenshots/
│   ├── compose-build-up.png
│   └── app-running.png
└── Docker/
    ├── compose.yml
    ├── web/    # Nginx Dockerfile
    ├── app/    # Tomcat Dockerfile
    └── db/     # MySQL Dockerfile 
```

## Stack

| Service | Container | Image | Host port → container port |
|---|---|---|---|
| Nginx (web) | `vproweb` | `adityadev1742k/vprofileweb` (custom) | 800 → 80 |
| Tomcat (app) | `vproapp` | `adityadev1742k/vprofileapp` (custom) | 8080 → 8080 |
| MySQL (database) | `vprodb` | `adityadev1742k/vprofiledb` (custom) | 3306 → 3306 |
| Memcached (cache) | `vprocache01` | `memcached` (official) | 11211 → 11211 |
| RabbitMQ (broker) | `vpromq01` | `rabbitmq` (official) | 5672 → 5672 |

## What I did

1. Used a Vagrant VM (Ubuntu Jammy) as the Docker host.
2. Created repositories on Docker Hub for the custom images.
3. Wrote Dockerfiles for the three custom images:
   - **Nginx:** replaces the default config with the vProfile proxy config.
   - **Tomcat:** multi-stage build. The first stage builds the WAR with Maven, and the final stage copies only that artifact.
   - **MySQL:** loads `db_backup.sql` on first initialization.
4. Wrote `compose.yml` to run all five services, with volumes for application and database data.
5. Built the images, started the stack and tested it from the browser.

## How to run

Run these on the Docker host, starting from the project folder:

```bash
cd docker
docker compose build
docker compose up -d
docker ps
```

## Verify

On the Docker host:

```bash
curl -I http://localhost:800
```

The response should be `HTTP/1.1 200`. From a browser on the machine running the VM, open `http://<vm-ip>:800` (`http://192.168.56.16:800` in my setup) and log in.

## Clean up

```bash
docker compose down      # stop and remove containers, keep data
docker compose down -v   # also delete the volumes
```

## Screenshots

### Image build and stack startup
![Docker Compose build and up](screenshots/compose-build-up.png)

### Application running in the browser
![vProfile users page with running containers](screenshots/app-running.png)

