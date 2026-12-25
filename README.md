# 🐳 Jenkins on Docker

A Docker Compose learning setup for a quick local Jenkins install. Not for production.

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED) ![Jenkins](https://img.shields.io/badge/Jenkins-LTS_JDK21-D24939)

## What's inside

- `Dockerfile`: Jenkins LTS (JDK 21) with the Docker CLI added
- `docker-compose.yml`: Jenkins plus a Docker-in-Docker service over TLS
- Persistent named volumes
- Web UI on port 8080, agent port 50000

## Run locally

Install Docker (for example Docker Desktop), then:

```bash
git clone https://github.com/s-kumar00/Docker_Repo.git
cd Docker_Repo
docker build -t my-jenkins .
docker compose up -d
```

Open http://localhost:8080 and finish the setup wizard. Get the unlock password with:

```bash
docker exec my-jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Stop with `docker compose down`. To also delete all data and images:
`docker compose down --volumes --rmi all`

## Credits

Mostly based on the [official Jenkins Docker instructions](https://www.jenkins.io/doc/book/installing/docker/),
using Docker Compose to reduce the number of steps.

Set up by [Sikandar Kumar](https://github.com/s-kumar00).
