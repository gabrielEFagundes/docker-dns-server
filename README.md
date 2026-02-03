# Docker 🐳

### Basic Dockerfile commands:

```bash
FROM          - Add
MAINTAINER    - Entrypoint
LABEL         - Volume
RUN           - User
CMD           - Workdir
EXPOSE        - On Build
ENV
COPY
```

### Useful commands:

```bash
docker build -t image-name path\to\image              - Builds the Image
docker run image-name                                 - Runs the Image
docker image ls                                       - Lists all Images
docker container ls -a                                - Lists all Containers
```

### Container Management

```bash
docker run -p 8080:80 SERVICE
               *port

docker container logs -f CONTAINER_ID

docker start OR stop CONTAINER_ID                    - Starts or stops the Container
docker exec -it CONTAINER_ID                         - Executes the Container
```

### Image Management

```bash
docker pull REGISTRY/IMAGE:TAG                       - Pulls your image from Docker Hub
              *usually your user and image tag

docker push image-name                               - Pushes your image to Docker Hub
```
