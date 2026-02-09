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

---

### Creating a recursive DNS server with Docker

```bash
docker run -it --name srv-dns -p 53:53/udp -p 53:53/tcp ubuntu        - Port 53 is the default one for DNS [!]
```

> [!IMPORTANT]
> Linux will automatically start after that, so we'll keep going on linux:

```bash
apt-get update
apt-get install bind9 bind9utils dnsutils vim -y                      - NVIM is better btw
cd /etc/bind                                                          - Main folder for bind's configuration files
```

> [!TIP]
> We'll start our configs through named.conf.options

```c
vim named.conf.options

options {
        // defines the production folder for the server
        directory "/var/cache/bind";

        // will allow any server to make queries on our server
        allow-query{
                any;
        };

        // those are our forwarders
        forwarders {
                8.8.8.8;
        };

        // this lil' bro will add an extra layer of security, the dnssec
        // basically, it'll verify the user's digital signatures
        dnssec-validation auto;

        // this will define which ipv6 interfaces the server's going to hear
        listen-on-v6 { any; };
};
```

> [!IMPORTANT]
> After that config, we can already start bind, we'll use the following commands:

```bash
service named status                                                  - Just checking bind's status
service named start                                                   - Will fail if named.config isn't correctly configured
```

### Creating an authoritative DNS server with Docker

#### BUT, before that, we'll create and configure the zones

> [!WARNING]
> We'll keep going on the same linux instance, so no need to create a new one if you don't want to.

```c
vim named.conf.local

// here we'll define the name of the domain we're creating
zone "lab.local"{
        type master; // tells that this server has the official copy of this zone

        file "/etc/bind/db.lab.local"; // path to the file that holds the IP registers
};
```

Then, we'll create our new file, db.lab.local:

```bash
vim db.lab.local


```
