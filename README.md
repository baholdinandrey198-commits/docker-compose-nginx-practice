# Docker Compose Nginx Web Server

## Project Description

This is a personal DevOps learning project that demonstrates how to deploy and manage an Nginx web server using Docker Compose.

The project runs an Nginx container and serves a custom HTML page.

## Technologies

- Ubuntu Server
- Docker Engine
- Docker Compose
- Nginx (Alpine)
- Linux command line

## Architecture

- Nginx runs inside a Docker container.
- Host port `8081` is mapped to container port `80`.
- Local `html` directory is mounted as read-only.
- Container restart policy is set to `unless-stopped`.

## How to Run

Check the configuration:

    docker compose config

Start the service:

    docker compose up -d

Check container status:

    docker compose ps

Open in a browser:

    http://localhost:8081

View logs:

    docker compose logs -f web

Stop the service:

    docker compose down

## Skills Demonstrated

- Docker container management
- Docker Compose configuration
- Port mapping
- Bind mounts
- Read-only volume mounts
- Container restart policies
- Nginx deployment
- Log inspection
- HTTP service verification
- Basic resource monitoring

## Project Status

Successfully deployed and tested in a local Ubuntu Server environment.

This is a personal learning project, not a production deployment.
