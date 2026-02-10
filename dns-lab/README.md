### Automated Files - Dockerfile

This folder contains the same files we've configured before inside our Ubuntu image, all you have to do is build the `Dockerfile`.

All we did before was manual configuration, this will configure everything we did, but completely by itself.

> [!IMPORTANT]
> The files inside this folder contains the same configurations on the manual section, just without the comments.
> If you find any bugs, please, report them.

---

Use those commands on this directory, after cloning this repo:

```bash
docker build -t srv-dns-auto .
docker run -d --name srv-dns-auto -p 53:53/udp -p 53:53/tcp srv-dns-auto
docker exec -it srv-dns-auto /bin/bash                                         - Just to enter the image
```

### Automated Files - docker-compose.yml

This is an even easier way of creating a DNS server on Linux, with only this little .yml file guy!

It's almost the same thing as the Dockerfile or the other commands we were using on the Linux image, just waaaay faster and easier.

> [!IMPORTANT]
> The files inside this folder contains the same configurations on the manual section, just without the comments.
> If you find any bugs, please, report them.

---

Use this command and the container with the image will both run!

```bash
docker compose up                                                              - Just this!
```