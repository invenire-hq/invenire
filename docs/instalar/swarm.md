Português | [English](../en/install/swarm.md)

# Instalar num Docker Swarm

Para quando o Invenire vai rodar num **Docker Swarm**, atrás de um proxy reverso que termina o
TLS com um certificado público. É o cenário do [proxy reverso](proxy-reverso.md), com o que o
Swarm muda: o servidor não publica porta nenhuma, e o proxy o alcança por uma rede overlay
cifrada do próprio stack.

As máquinas e o navegador chamam o Invenire por um **subdomínio** (nos exemplos,
`invenire.exemplo.org`), nunca por um IP: o proxy escolhe o site pelo nome pedido. Os IPs e
faixas que aparecem abaixo são só os da rede interna do Docker, entre o proxy e o servidor. Num
subcaminho (`exemplo.org/invenire/`) não funciona.

> **Estado:** testado num Swarm de um nó (Docker 29), com o Nginx do passo 6: deploy, TLS 1.3,
> `--trusted-proxies`, corpo de 32 MiB, cadastro e envio de um agente pelo proxy, backup,
> restauração e atualização. Não testado ainda: vários nós (a rede cifrada entre eles), o IP
> real do cliente com `mode: host`, os ganchos do certbot e o Traefik. Se você rodar, conte
> como foi.

Sem Swarm (um Docker comum, numa máquina só), use o [proxy reverso](proxy-reverso.md). Não é o
seu caso? Veja [qual cenário escolher](escolha.md).

## O que muda em relação ao compose

| | `compose.proxy.yml` | `compose.swarm.yml` |
|---|---|---|
| Como sobe | `docker compose up -d --wait` | `docker stack deploy -c compose.swarm.yml invenire` |
| `.env` | lido sozinho | carregado à mão (`set -a; . ./.env; set +a`) |
| Imagem | publicada ou montada daqui (`--build`) | só a publicada; fixe a versão |
| Como o proxy chega ao servidor | `127.0.0.1:8080` | nome `invenire_server` na rede overlay `invenire_proxy` |
| `--trusted-proxies` | gateway da rede do compose (`172.31.250.0/24`) | faixa da rede `invenire_proxy` (`10.250.0.0/24`) |
| Volumes | na máquina | no nó marcado com `invenire.dados=true` |
| Réplicas do servidor | uma | uma (a CA e a chave-mestra ficam no volume local) |

Por que o servidor não publica porta: no Swarm, uma porta publicada abre em **todas as
interfaces de todos os nós** (o `127.0.0.1:` da frente é ignorado), e por ela passaria HTTP puro.

## O que você precisa

- Um Swarm de pé (`docker node ls` responde num manager), com Docker Engine 24 ou mais novo.
- Entre os nós, além das portas do Swarm (2377/tcp, 7946/tcp e udp, 4789/udp), o protocolo
  **ESP (IP 50)**: a rede entre o proxy e o servidor é cifrada com IPsec.
- Um **subdomínio** só para o Invenire, apontando para o nó (ou nós) onde o proxy publica 80 e
  443.
- Um certificado para ele: o que o proxy já usa, ou um novo pelo certbot (passo 5).

## 1. Baixar o Invenire

Num manager:

```sh
sudo git clone https://github.com/invenire-hq/invenire.git /opt/invenire
cd /opt/invenire/deploy/servidor
```

## 2. Escolher o nó dos dados

O banco e os dados do servidor ficam em volumes locais. Se o Swarm movesse os serviços para
outro nó, eles subiriam vazios. Por isso os dois ficam presos ao nó que você marcar:

```sh
docker node ls
docker node update --label-add invenire.dados=true <nome do nó>
```

## 3. Configurar

```sh
sudo cp .env.example .env
openssl rand -hex 24
sudo nano .env
```

No `.env`:

```ini
INVENIRE_PG_PASSWORD=<a senha que o openssl gerou>
INVENIRE_VERSION=0.1.0
```

O `COMPOSE_FILE` não vale aqui: o arquivo vai no `-c` do `docker stack deploy`. Fixe a versão:
com `latest`, cada atualização do serviço pode trocar de versão sem você decidir.

## 4. Subir o stack

```sh
set -a; . ./.env; set +a
sudo -E docker stack deploy -c compose.swarm.yml invenire
```

O nome do stack (`invenire`) entra no nome dos serviços (`invenire_server`), da rede
(`invenire_proxy`) e dos volumes (`invenire_data`). Os arquivos de exemplo usam esse nome; se
usar outro, troque nos dois lugares.

Se já existir um volume com esse nome no nó (`docker volume ls`; um compose de projeto
`invenire`, por exemplo, cria `invenire_pgdata`), o Swarm o **reaproveita**: o servidor falha
com "password authentication failed", e o banco que estava lá fica exposto ao stack. Nesse caso
use outro nome de stack.

Na primeira vez o servidor pode reiniciar uma ou duas vezes enquanto o PostgreSQL sobe: o Swarm
não espera um serviço pelo outro.

**Conferir.** Os dois serviços mostram `1/1` em `docker stack services invenire`, e:

```sh
docker service logs invenire_server 2>&1 | grep "no ar"
```

```
invenire_server.1.…  | {"time":"…","level":"INFO","msg":"invenire-server no ar, em HTTP atrás de proxy",…,"trusted_proxies":"10.250.0.0/24"}
```

Se um serviço fica em `0/1`, `docker service ps --no-trunc invenire_server` diz por quê;
"no suitable node" é o rótulo do passo 2 faltando.

## 5. Certificado

Se você já tem um certificado para o subdomínio, pule para o passo 6 e use os caminhos dele.

Senão, no nó onde o Nginx vai rodar (marque-o com `docker node update --label-add
invenire.proxy=true <nó>`), com o subdomínio apontando para ele e a porta 80 ainda livre:

```sh
sudo apt install certbot
sudo certbot certonly --standalone -d invenire.exemplo.org
```

A renovação também usa a porta 80, que passa a ser do Nginx. Se esse nó for um manager, os
ganchos abaixo param o Nginx durante a renovação (alguns segundos, de dois em dois meses; os
agentes guardam os inventários na fila e mandam depois):

```sh
printf '#!/bin/sh\ndocker service scale proxy_nginx=0\n' | sudo tee /etc/letsencrypt/renewal-hooks/pre/parar-nginx
printf '#!/bin/sh\ndocker service scale proxy_nginx=1\n' | sudo tee /etc/letsencrypt/renewal-hooks/post/subir-nginx
sudo chmod +x /etc/letsencrypt/renewal-hooks/pre/parar-nginx /etc/letsencrypt/renewal-hooks/post/subir-nginx
```

Num nó worker o `docker service scale` não funciona; aí use o certificado que o proxy da
organização já tem, ou tire-o por DNS (`certbot` com o plugin do seu provedor de DNS).

## 6. Nginx

O Nginx roda como serviço do Swarm, ligado à rede `invenire_proxy`. Copie a configuração e
troque o domínio:

```sh
sudo mkdir -p /opt/proxy
sudo cp /opt/invenire/deploy/servidor/nginx/invenire-swarm.conf /opt/proxy/invenire.conf
sudo sed -i 's/invenire.exemplo.org/SEU.DOMINIO/g' /opt/proxy/invenire.conf
```

Ela é a mesma do [proxy reverso](proxy-reverso.md#5-nginx), com duas diferenças: o destino é
`http://invenire_server:8080`, e o nome é resolvido pelo DNS do Docker a cada requisição
(`resolver 127.0.0.11`), para o Nginx subir mesmo com o Invenire fora do ar.

O stack do Nginx, em `/opt/proxy/proxy.yml`:

```yaml
services:
  nginx:
    image: nginx:1.28-alpine
    ports:
      # mode: host, e não o ingress do Swarm: com o ingress, o Nginx veria
      # todos os clientes com o mesmo IP interno, e os logs e o limite de
      # tentativas de login do Invenire também.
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

Se o Nginx já existe como serviço do Swarm, basta pôr nele a rede `invenire_proxy` (como
`external`) e o arquivo `invenire.conf`. Depois de mudar a configuração ou renovar o
certificado fora dos ganchos do passo 5, `docker service update --force proxy_nginx` recarrega.

**Conferir**, de qualquer máquina:

```sh
curl -s -o /dev/null -w '%{http_code}\n' https://invenire.exemplo.org/healthz
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' http://invenire.exemplo.org/
```

O primeiro mostra `204`, sem erro de certificado; o segundo,
`301 https://invenire.exemplo.org/`. Problemas: [Quando dá errado](#quando-dá-errado).

## 7. Primeira configuração e primeira máquina

Pegue o código:

```sh
docker service logs invenire_server 2>&1 | grep "primeira configuração"
```

Daqui em diante é igual ao [proxy reverso, do passo 6 em diante](proxy-reverso.md#6-primeira-configuração-no-painel):
painel em `https://invenire.exemplo.org/`, token de cadastro, instalação na primeira máquina e a
máquina `em-dia`.

## Comandos do dia a dia

Os comandos do resto da documentação usam `docker compose`. No Swarm:

| Compose | Swarm |
|---|---|
| `docker compose ps` | `docker stack services invenire` e `docker stack ps invenire` |
| `docker compose logs server` | `docker service logs invenire_server` |
| `docker compose exec server invenire-server …` | no nó dos dados: `docker exec $(docker ps -qf label=com.docker.swarm.service.name=invenire_server) invenire-server …` |
| `docker compose up -d --wait` | `set -a; . ./.env; set +a; docker stack deploy -c compose.swarm.yml invenire` |
| `docker compose down` | `docker stack rm invenire` (os volumes ficam; a rede `invenire_proxy` só sai depois do stack do proxy) |

Por exemplo, o `status`, no nó dos dados:

```sh
docker exec $(docker ps -qf label=com.docker.swarm.service.name=invenire_server) \
  invenire-server status --tenant "Minha Organização"
```

## Backup

No nó dos dados, na pasta `deploy/servidor` (o repositório precisa estar também nesse nó, ou
copie só o `backup.sh`):

```sh
sudo INVENIRE_STACK=invenire ./backup.sh /var/backups/invenire
```

Grava o mesmo que no compose ([operacao.md](../operacao.md#backup)): o dump do banco e a pasta
`data/` (CA e chave-mestra), com `SHA256SUMS`. No cron:

```
0 2 * * * cd /opt/invenire/deploy/servidor && INVENIRE_STACK=invenire ./backup.sh /var/backups/invenire
```

## Restauração

O `restaurar.sh` é do compose. No Swarm, suba o stack normalmente (passos 2 a 4, no nó que vai
guardar os dados), e depois, nesse nó, com `B` apontando para a pasta do backup:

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

**Apaga** o que houver no banco e nos dados do servidor.

## Atualizar

```sh
cd /opt/invenire && sudo git pull && cd deploy/servidor
sudo nano .env    # INVENIRE_VERSION para a versão nova
set -a; . ./.env; set +a
sudo -E docker stack deploy -c compose.swarm.yml invenire
```

O Swarm para o servidor antigo antes de subir o novo (`order: stop-first`) e volta para o
anterior se o novo não ficar saudável. Faça o backup antes.

## Variações

### Proxy fora do Swarm

**Nginx num contêiner comum** (`docker run` ou `docker compose`, num nó do Swarm): a rede
`invenire_proxy` aceita contêineres de fora do Swarm (`attachable`). No compose do Nginx:

```yaml
networks:
  invenire_proxy:
    external: true
```

e o serviço do Nginx nessa rede. O resto é como no passo 6.

**Nginx instalado direto na máquina** (sem Docker): ele não entra numa rede overlay, então o
servidor precisa publicar a porta. Acrescente ao `server` do `compose.swarm.yml`:

```yaml
    ports:
      - { target: 8080, published: 8080, protocol: tcp, mode: host }
```

Com `mode: host` a porta abre só no nó dos dados, mas em **todas as interfaces** dele: feche a
8080 no firewall para tudo que não seja o Nginx. No Nginx, `proxy_pass` para o IP desse nó,
porta 8080. O endereço de onde o Nginx chega ao servidor depende da rede da máquina: suba sem
mudar `INVENIRE_TRUSTED_PROXIES`, faça uma requisição pelo Nginx e ponha nele o endereço que o
`403` "… vindo de <endereço>, fora de --trusted-proxies" mostrar.

### Traefik

Não testado. O Traefik entra na rede `invenire_proxy` e lê os rótulos do serviço. No `server`
do `compose.swarm.yml`, dentro de `deploy:`:

```yaml
      labels:
        - traefik.enable=true
        - traefik.http.routers.invenire.rule=Host(`invenire.exemplo.org`)
        - traefik.http.routers.invenire.entrypoints=websecure
        - traefik.http.routers.invenire.tls.certresolver=letsencrypt
        - traefik.http.services.invenire.loadbalancer.server.port=8080
        - traefik.swarm.network=invenire_proxy    # Traefik 2: traefik.docker.network
```

Os nomes `websecure` e `letsencrypt` são os do seu Traefik. Como no Nginx, publique 80 e 443 do
Traefik em `mode: host`, e redirecione HTTP para HTTPS no entrypoint `web`. Os requisitos de
qualquer proxy estão em [proxy-reverso.md](proxy-reverso.md#outros-proxies).

## Quando dá errado

| Sintoma | Causa | O que fazer |
|---|---|---|
| serviço em `0/1`, "no suitable node" | nenhum nó com o rótulo | `docker node update --label-add invenire.dados=true <nó>` (ou `invenire.proxy`) |
| servidor em `0/1`, "Pool overlaps with other one on this address space" | a faixa da rede `proxy` colide com outra rede do nó | `docker network inspect` nas redes do nó; troque a `subnet` no `compose.swarm.yml` e em `INVENIRE_TRUSTED_PROXIES`, `docker stack rm` e suba de novo |
| servidor reiniciando, "password authentication failed" no log da tarefa | o volume do banco já existia com outra senha (nome de stack repetido, ou senha trocada no `.env`) | veja o passo 4; a senha só vale na criação do volume |
| o Nginx não sobe: "network invenire_proxy not found" | o stack do Invenire ainda não subiu, ou tem outro nome | suba o stack `invenire` antes do `proxy` |
| `502`/`504` só com o proxy e o servidor em nós diferentes | o ESP (IP 50) está bloqueado entre os nós | libere o ESP no firewall entre os nós |
| `502` sempre | o servidor não está de pé, ou o Nginx não está na rede `invenire_proxy` | `docker stack ps invenire`; `docker service inspect proxy_nginx` |
| `403` "… fora de --trusted-proxies" | o proxy chega por outra rede | ponha o endereço que a mensagem mostra em `INVENIRE_TRUSTED_PROXIES` e suba o stack de novo |
| todos os acessos com o mesmo IP nos logs | portas do proxy no ingress do Swarm | publique 80 e 443 do proxy em `mode: host` |
| servidor subiu vazio (pede a primeira configuração de novo) | o rótulo `invenire.dados` mudou de nó | volte o rótulo para o nó antigo; os volumes continuam lá |

Os outros sintomas (`413`, `401`, TLS 1.3, `Host`) são os do
[proxy reverso](../problemas.md#proxy-reverso).
