# we'll use Ubuntu's official image, but you can use whatever you'd like
# BUTTTT, remember that those commands are meant to be used on Debian based linux distros!
FROM ubuntu:latest

RUN apt-get update && apt-get install bind9 bind9utils dnsutils vim -y

COPY named.conf.options /etc/bind/named.conf.options
COPY named.conf.local /etc/bind/named.conf.local
COPY db.lab.local /etc/bind/db.lab.local
COPY db.172.17 /etc/bind/db.172.17

# we gotta expose this beautiful DNS port
EXPOSE 53/udp 53/tcp

CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]