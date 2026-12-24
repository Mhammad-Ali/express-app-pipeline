# Express App Deployment Pipeline

A small Express app with a full deployment pipeline, built for Part 3 of [DevOps with Docker](https://courses.mooc.fi/org/uh-cs/courses/devops-with-docker) (University of Helsinki × Eficode).

## How it works

```
git push to main
   └─► GitHub Actions: build the image for linux/amd64 and linux/arm64
          └─► push to Docker Hub (muhammadali077/express-app:latest)
                 └─► Watchtower on the server notices the new image
                        └─► restarts the app container with it
```

- **`.github/workflows/main.yml`**: on every push to `main`, sets up QEMU and Buildx, logs in to Docker Hub with repository secrets, then builds and pushes a multi-architecture image.
- **`docker-compose.yaml`**: runs the app and [Watchtower](https://github.com/nicholas-fedor/watchtower). Watchtower checks Docker Hub every 60 seconds and updates only containers labelled for it.
- **`Dockerfile`** and **`index.js`**: the Express app itself, listening on port 8080.

## Run it

```bash
docker compose up -d
# open http://localhost:8080
```

To deploy a change, push to `main`. The new image reaches the running server within about a minute, with no manual steps.

## Secrets

The workflow needs two repository secrets: `DOCKER_USERNAME` and `DOCKER_PASSWORD` (a Docker Hub access token).
