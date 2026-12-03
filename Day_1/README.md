# Day 1: Containers and Docker Fundamentals

This lesson introduces containerization and the Docker workflow used to package and run an application. These concepts provide useful background for understanding Kubernetes workloads and container images.

## Learning objectives

- Explain the differences between virtual machines and containers.
- Describe the purpose of container images and containers.
- Build, tag, and publish an image to a container registry.
- Use common Docker commands to inspect and manage containers.

## Example Dockerfile

The application in this directory is a Node.js service. This example installs production dependencies and starts the application:

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
EXPOSE 3000
CMD ["node", "src/index.js"]
```

`EXPOSE` documents the intended container port; it does not publish that port on the host by itself.

## Build and publish an image

Replace `APP_IMAGE` and `REGISTRY_USER` with values appropriate for your image and registry. Authenticate interactively with `docker login`; do not put credentials in shell history or source files.

```bash
docker build -t APP_IMAGE:latest .
docker images
docker tag APP_IMAGE:latest REGISTRY_USER/APP_IMAGE:latest
docker login
docker push REGISTRY_USER/APP_IMAGE:latest
```

To run the image locally and map host port 3000 to container port 3000:

```bash
docker run --rm -p 3000:3000 APP_IMAGE:latest
```

## Useful Docker commands

```bash
docker ps                 # Running containers
docker ps -a              # All containers
docker logs CONTAINER     # Container logs
docker stop CONTAINER
docker rm CONTAINER        # Remove a stopped container
docker rmi IMAGE           # Remove an image
```

## Practice

1. Build the image from this directory.
2. Run it locally and verify the application responds on port 3000.
3. Inspect its logs, stop it, and remove it.
4. If you have registry access, tag and push the image, then pull it into a separate environment.

## Related files

- `Dockerfile` — image build instructions.
- `package.json` and `yarn.lock` — application dependencies.
- `src/` — application source code.
