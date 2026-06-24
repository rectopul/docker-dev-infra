# Docker Dev Infra

Stack central para a VPS de desenvolvimento. Ela cria a rede Docker `dev-shared`
e concentra os serviços compartilhados pelos projetos:

- MariaDB/MySQL: `dev-mysql:3306`
- Postgres/PostGIS: `dev-postgres:5432`
- Redis: `dev-redis:6379`
- phpMyAdmin: `dev-phpmyadmin:80`
- pgAdmin: `dev-pgadmin:80`
- Cloudflared: `dev-cloudflared`

## Subir infraestrutura

```bash
cd /home/rogerio/docker-dev-infra
cp .env.example .env
docker compose up -d mysql postgres redis phpmyadmin pgadmin
```

Para subir o túnel depois de preencher `CLOUDFLARE_TUNNEL_TOKEN` no `.env`:

```bash
docker compose --profile tunnel up -d cloudflared
```

## Serviços para configurar no Cloudflare Tunnel

No painel do Cloudflare Zero Trust, os public hostnames podem apontar para os
nomes internos da rede Docker:

- Uberking API: `http://uberking-nginx`
- Floovi API: `http://floovi-api:3001`
- phpMyAdmin: `http://dev-phpmyadmin`
- pgAdmin: `http://dev-pgadmin`

## Bancos iniciais

Os defaults estão alinhados com os dois projetos atuais:

- Uberking usa MariaDB/MySQL: database `uberking`, user `uberking`.
- Floovi usa Postgres/PostGIS: database `floovi`, user `postgres`.

Se alterar senhas ou nomes no `.env` desta stack, ajuste também os compose files
dos projetos ou defina as variáveis `DOCKER_DATABASE_URL`/`DOCKER_REDIS_URL` no
compose do projeto afetado.
