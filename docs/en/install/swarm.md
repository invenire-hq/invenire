[Português](../../instalar/swarm.md) | English

# Installing on Docker Swarm

For when Invenire will run on a **Docker Swarm**, behind a reverse proxy that terminates TLS with
a public certificate. It is the [reverse proxy](reverse-proxy.md) scenario, with what Swarm
changes: the server publishes no port at all, and the proxy reaches it through an encrypted
overlay network belonging to the stack itself.

Machines and the browser reach Invenire through a **subdomain** (in the examples,
`invenire.exemplo.org`), never through an IP: the proxy picks the site by the requested name.
The IPs and ranges below are only those of Docker's internal network, between the proxy and the
server. A subpath (`exemplo.org/invenire/`) does not work.

> **Status:** tested on a single-node Swarm (Docker 29), with the step 6 Nginx: deploy, TLS 1.3,
> `--trusted-proxies`, 32 MiB bodies, enrolling an agent and sending through the proxy, backup,
> restore and update. Not tested yet: several nodes (the encrypted network between them), the
> client's real IP with `mode: host`, the certbot hooks and Traefik. If you run it, let us know
> how it went.

Without Swarm (plain Docker on a single machine), use the [reverse proxy](reverse-proxy.md)
guide. Not your case? See [which scenario to choose](choosing.md).

## What changes compared to compose

| | `compose.proxy.yml` | `compose.swarm.yml` |
|---|---|---|
| How it starts | `docker compose up -d --wait` | `docker stack deploy -c compose.swarm.yml invenire` |
| `.env` | read automatically | loaded by hand (`set -a; . ./.env; set +a`) |
| Image | published, or built from here (`--build`) | only the published one; pin the version |
| How the proxy reaches the server | `127.0.0.1:8080` | name `invenire_server` on the `invenire_proxy` overlay network |
| `--trusted-proxies` | gateway of the compose network (`172.31.250.0/24`) | range of the `invenire_proxy` network (`10.250.0.0/24`) |
| Volumes | on the machine | on the node labeled `invenire.dados=true` |
| Server replicas | one | one (the CA and the master key live on the local volume) |

Why the server publishes no port: in Swarm, a published port opens on **every interface of
every node** (a leading `127.0.0.1:` is ignored), and plain HTTP would go through it.

## What you need

- A running Swarm (`docker node ls` answers on a manager), with Docker Engine 24 or newer.
- Between the nodes, besides the Swarm ports (2377/tcp, 7946/tcp and udp, 4789/udp), the **ESP
  protocol (IP 50)**: the network between the proxy and the server is encrypted with IPsec.
- A **subdomain** just for Invenire, pointing to the node (or nodes) where the proxy publishes
  80 and 443.
- A certificate for it: the one the proxy already uses, or a new one from certbot (step 5).

## 1. Download Invenire

On a manager:

```sh
sudo git clone https://github.com/invenire-hq/invenire.git /opt/invenire
cd /opt/invenire/deploy/servidor
```

## 2. Choose the data node

The database and the server's data live on local volumes. If Swarm moved the services to another
node, they would start empty. So both are pinned to the node you label:

```sh
docker node ls
docker node update --label-add invenire.dados=true <node name>
```

## 3. Configure

```sh
sudo cp .env.example .env
openssl rand -hex 24
sudo nano .env
```

In `.env`:

```ini
INVENIRE_PG_PASSWORD=<the password openssl generated>
INVENIRE_VERSION=0.1.0
```

`COMPOSE_FILE` does not apply here: the file goes in the `-c` of `docker stack deploy`. Pin the
version: with `latest`, each service update may change versions without you deciding.

## 4. Start the stack

```sh
set -a; . ./.env; set +a
sudo -E docker stack deploy -c compose.swarm.yml invenire
```

The stack name (`invenire`) becomes part of the service names (`invenire_server`), the network
(`invenire_proxy`) and the volumes (`invenire_data`). The example files use that name; if you
use another, change it in both places.

If a volume with that name already exists on the node (`docker volume ls`; a compose project
named `invenire`, for example, creates `invenire_pgdata`), Swarm **reuses** it: the server fails
with "password authentication failed", and the database that was there is exposed to the stack.
In that case use another stack name.

The first time, the server may restart once or twice while PostgreSQL comes up: Swarm does not
make one service wait for another.

**Check.** Both services show `1/1` in `docker stack services invenire`, and:

```sh
docker service logs invenire_server 2>&1 | grep "no ar"
```

```
invenire_server.1.…  | {"time":"…","level":"INFO","msg":"invenire-server no ar, em HTTP atrás de proxy",…,"trusted_proxies":"10.250.0.0/24"}
```

If a service stays at `0/1`, `docker service ps --no-trunc invenire_server` says why; "no
suitable node" means the label from step 2 is missing.

## 5. Certificate

If you already have a certificate for the subdomain, skip to step 6 and use its paths.

Otherwise, on the node where Nginx will run (label it with `docker node update --label-add
invenire.proxy=true <node>`), with the subdomain pointing to it and port 80 still free:

```sh
sudo apt install certbot
sudo certbot certonly --standalone -d invenire.exemplo.org
```

Renewal also uses port 80, which now belongs to Nginx. If that node is a manager, the hooks
below stop Nginx during renewal (a few seconds, every two months; agents keep inventories in
their queue and send them later):

```sh
printf '#!/bin/sh\ndocker service scale proxy_nginx=0\n' | sudo tee /etc/letsencrypt/renewal-hooks/pre/parar-nginx
printf '#!/bin/sh\ndocker service scale proxy_nginx=1\n' | sudo tee /etc/letsencrypt/renewal-hooks/post/subir-nginx
sudo chmod +x /etc/letsencrypt/renewal-hooks/pre/parar-nginx /etc/letsencrypt/renewal-hooks/post/subir-nginx
```

On a worker node `docker service scale` does not work; there, use the certificate your
organization's proxy already has, or obtain it through DNS (`certbot` with your DNS provider's
plugin).

## 6. Nginx

Nginx runs as a Swarm service attached to the `invenire_proxy` network. Copy the configuration
and set the domain:

```sh
sudo mkdir -p /opt/proxy
sudo cp /opt/invenire/deploy/servidor/nginx/invenire-swarm.conf /opt/proxy/invenire.conf
sudo sed -i 's/invenire.exemplo.org/YOUR.DOMAIN/g' /opt/proxy/invenire.conf
```

It is the same as in the [reverse proxy](reverse-proxy.md#5-nginx) guide, with two differences:
the target is `http://invenire_server:8080`, and the name is resolved by Docker's DNS on every
request (`resolver 127.0.0.11`), so Nginx starts even with Invenire down.

The Nginx stack, in `/opt/proxy/proxy.yml`:

```yaml
services:
  nginx:
    image: nginx:1.28-alpine
    ports:
      # mode: host, not the Swarm ingress: with the ingress, Nginx would
      # see every client with the same internal IP, and so would Invenire's
      # logs and login rate limit.
      - { target: 80, published: 80, protocol: tcp, mode: host }
      - { target: 443, published: 443, protocol: tcp, mode: host }
    volumes:
      - /opt/proxy/invenire.conf:/etc/nginx/conf.d/invenire.conf:ro
      - /etc/letsencrypt:/etc/letsencrypt:ro
    networks:
      - invenire_proxy
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.invenire.proxy == true

networks:
  invenire_proxy:
    external: true
```

```sh
sudo docker stack deploy -c /opt/proxy/proxy.yml proxy
```

If Nginx already runs as a Swarm service, just add the `invenire_proxy` network (as `external`)
and the `invenire.conf` file to it. After changing the configuration, or renewing the
certificate outside the step 5 hooks, `docker service update --force proxy_nginx` reloads it.

**Check**, from any machine:

```sh
curl -s -o /dev/null -w '%{http_code}\n' https://invenire.exemplo.org/healthz
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' http://invenire.exemplo.org/
```

The first shows `204`, with no certificate error; the second,
`301 https://invenire.exemplo.org/`. Problems: [When it goes wrong](#when-it-goes-wrong).

## 7. First-time setup and first machine

Get the code:

```sh
docker service logs invenire_server 2>&1 | grep "primeira configuração"
```

From here on it is the same as the [reverse proxy guide, from step 6 on](reverse-proxy.md#6-first-time-setup-in-the-dashboard):
dashboard at `https://invenire.exemplo.org/`, enrollment token, installing on the first machine
and the machine showing `em-dia`.

## Day-to-day commands

The rest of the documentation uses `docker compose`. On Swarm:

| Compose | Swarm |
|---|---|
| `docker compose ps` | `docker stack services invenire` and `docker stack ps invenire` |
| `docker compose logs server` | `docker service logs invenire_server` |
| `docker compose exec server invenire-server …` | on the data node: `docker exec $(docker ps -qf label=com.docker.swarm.service.name=invenire_server) invenire-server …` |
| `docker compose up -d --wait` | `set -a; . ./.env; set +a; docker stack deploy -c compose.swarm.yml invenire` |
| `docker compose down` | `docker stack rm invenire` (volumes stay; the `invenire_proxy` network only goes away after the proxy stack) |

For example, `status`, on the data node:

```sh
docker exec $(docker ps -qf label=com.docker.swarm.service.name=invenire_server) \
  invenire-server status --tenant "My Organization"
```

## Backup

On the data node, in the `deploy/servidor` folder (the repository must also be on that node, or
copy just `backup.sh`):

```sh
sudo INVENIRE_STACK=invenire ./backup.sh /var/backups/invenire
```

It saves the same as with compose ([operations.md](../operations.md#backup)): the database dump
and the `data/` folder (CA and master key), with `SHA256SUMS`. In cron:

```
0 2 * * * cd /opt/invenire/deploy/servidor && INVENIRE_STACK=invenire ./backup.sh /var/backups/invenire
```

## Restore

`restaurar.sh` is for compose. On Swarm, start the stack normally (steps 2 to 4, on the node
that will hold the data), and then, on that node, with `B` pointing to the backup folder:

```sh
B=/var/backups/invenire/20261110-161950
(cd "$B" && sha256sum -c SHA256SUMS)

docker service scale invenire_server=0
docker exec -i $(docker ps -qf label=com.docker.swarm.service.name=invenire_postgres) \
  pg_restore -U invenire -d invenire --clean --if-exists --no-owner < "$B/invenire.dump"
docker run --rm -v invenire_data:/v -v "$B/data:/src:ro" alpine:3.20 sh -c \
  'rm -rf /v/data && mkdir -p /v/data && cp -a /src/. /v/data/ && chown -R 65532:65532 /v && chmod 700 /v/data && find /v/data -name "*.key" -exec chmod 600 {} +'
docker service scale invenire_server=1
```

It **erases** whatever is in the database and in the server's data.

## Update

```sh
cd /opt/invenire && sudo git pull && cd deploy/servidor
sudo nano .env    # INVENIRE_VERSION to the new version
set -a; . ./.env; set +a
sudo -E docker stack deploy -c compose.swarm.yml invenire
```

Swarm stops the old server before starting the new one (`order: stop-first`) and rolls back if
the new one does not become healthy. Take a backup first.

## Variations

### Proxy outside Swarm

**Nginx in a plain container** (`docker run` or `docker compose`, on a Swarm node): the
`invenire_proxy` network accepts containers from outside Swarm (`attachable`). In Nginx's
compose file:

```yaml
networks:
  invenire_proxy:
    external: true
```

and the Nginx service on that network. The rest is as in step 6.

**Nginx installed directly on the machine** (no Docker): it cannot join an overlay network, so
the server has to publish the port. Add to the `server` in `compose.swarm.yml`:

```yaml
    ports:
      - { target: 8080, published: 8080, protocol: tcp, mode: host }
```

With `mode: host` the port opens only on the data node, but on **all of its interfaces**: close
8080 in the firewall to everything but Nginx. In Nginx, `proxy_pass` to that node's IP, port
8080. The address Nginx reaches the server from depends on the machine's network: start without
changing `INVENIRE_TRUSTED_PROXIES`, make a request through Nginx, and set it to the address the
`403` "… vindo de <address>, fora de --trusted-proxies" shows.

### Traefik

Not tested. Traefik joins the `invenire_proxy` network and reads the service's labels. In the
`server` of `compose.swarm.yml`, under `deploy:`:

```yaml
      labels:
        - traefik.enable=true
        - traefik.http.routers.invenire.rule=Host(`invenire.exemplo.org`)
        - traefik.http.routers.invenire.entrypoints=websecure
        - traefik.http.routers.invenire.tls.certresolver=letsencrypt
        - traefik.http.services.invenire.loadbalancer.server.port=8080
        - traefik.swarm.network=invenire_proxy    # Traefik 2: traefik.docker.network
```

`websecure` and `letsencrypt` are whatever your Traefik calls them. As with Nginx, publish
Traefik's 80 and 443 in `mode: host`, and redirect HTTP to HTTPS on the `web` entrypoint. The
requirements for any proxy are in [reverse-proxy.md](reverse-proxy.md#other-proxies).

## When it goes wrong

| Symptom | Cause | What to do |
|---|---|---|
| service at `0/1`, "no suitable node" | no node has the label | `docker node update --label-add invenire.dados=true <node>` (or `invenire.proxy`) |
| server at `0/1`, "Pool overlaps with other one on this address space" | the `proxy` network range collides with another network on the node | `docker network inspect` the node's networks; change the `subnet` in `compose.swarm.yml` and in `INVENIRE_TRUSTED_PROXIES`, `docker stack rm` and deploy again |
| server restarting, "password authentication failed" in the task log | the database volume already existed with another password (repeated stack name, or password changed in `.env`) | see step 4; the password only applies when the volume is created |
| Nginx does not start: "network invenire_proxy not found" | the Invenire stack is not up yet, or has another name | deploy the `invenire` stack before `proxy` |
| `502`/`504` only when proxy and server are on different nodes | ESP (IP 50) is blocked between the nodes | allow ESP in the firewall between the nodes |
| `502` always | the server is not up, or Nginx is not on the `invenire_proxy` network | `docker stack ps invenire`; `docker service inspect proxy_nginx` |
| `403` "… fora de --trusted-proxies" | the proxy arrives through another network | put the address the message shows in `INVENIRE_TRUSTED_PROXIES` and deploy the stack again |
| every request with the same IP in the logs | proxy ports on the Swarm ingress | publish the proxy's 80 and 443 in `mode: host` |
| server came up empty (asks for first-time setup again) | the `invenire.dados` label moved to another node | move the label back to the old node; the volumes are still there |

The other symptoms (`413`, `401`, TLS 1.3, `Host`) are those of the
[reverse proxy](../troubleshooting.md#reverse-proxy).
