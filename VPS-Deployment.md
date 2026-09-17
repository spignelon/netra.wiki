# Deploying to a VPS (Docker + nginx or Caddy)

This page covers running IPGrab on a real VPS behind a proper reverse proxy with TLS — the
setup you want before pointing a real domain at it or sharing any capture links. IPGrab itself
stays exactly as lightweight either way: the container idles around **~24 MB RAM** and the
image is **~23 MB** (see the [README](https://github.com/spignelon/ipgrab#readme)); the
reverse proxy is what's doing the TLS termination work.

Both setups below assume:
- A VPS with Docker + Docker Compose installed.
- A domain (or subdomain) with an **A record pointing at the VPS's IP**.
- Ports `80` and `443` open (for the ACME HTTP-01 challenge / Let's Encrypt).

## Common first step: keep IPGrab off the public port

In `docker-compose.yml`, change the `ports` mapping so IPGrab only listens on `localhost`, not
on every interface — the reverse proxy is the only thing that should be reachable from the
internet:

```yaml
services:
  ipgrab:
    # ...
    ports:
      - "127.0.0.1:8080:8080"   # was "8080:8080"
```

Then set the real values in `.env`:

```bash
BASE_URL=https://links.yourdomain.com
TRUST_PROXY=true
COOKIE_SECURE=true
SESSION_SECRET=$(openssl rand -hex 32)
```

`TRUST_PROXY=true` is safe **only** because the reverse proxy is now the sole way to reach the
container (bound to `127.0.0.1`) — it tells IPGrab to trust the `X-Forwarded-For` header for
the real visitor IP instead of logging the proxy's own IP for every hit.

---

## Option A: Caddy (simplest — automatic HTTPS)

Caddy gets you a working TLS cert with essentially zero config. Add it as a second service in
the same `docker-compose.yml`:

```yaml
services:
  ipgrab:
    build: .
    restart: unless-stopped
    env_file: .env
    ports:
      - "127.0.0.1:8080:8080"
    volumes:
      - ipgrab_data:/data

  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    depends_on:
      - ipgrab

volumes:
  ipgrab_data:
  caddy_data:
  caddy_config:
```

`Caddyfile` (next to `docker-compose.yml`):

```caddyfile
links.yourdomain.com {
    reverse_proxy ipgrab:8080
}
```

That's it — Caddy requests and renews the Let's Encrypt certificate automatically the first
time it starts. Bring it up:

```bash
docker compose up -d --build
```

## Option B: nginx (more control, manual cert via Certbot)

nginx needs a certificate obtained separately (Certbot) before it can terminate TLS. This
example runs Certbot in standalone mode to get the initial cert, then nginx serves it.

**1. Get the certificate** (stop anything on port 80 first, or use nginx's own webroot
challenge if you already have nginx running for other sites):

```bash
docker run -it --rm -p 80:80 \
  -v "$(pwd)/certbot/conf:/etc/letsencrypt" \
  -v "$(pwd)/certbot/www:/var/www/certbot" \
  certbot/certbot certonly --standalone \
  -d links.yourdomain.com --email you@yourdomain.com --agree-tos --no-eff-email
```

**2. `nginx.conf`** (next to `docker-compose.yml`):

```nginx
events {}

http {
    server {
        listen 80;
        server_name links.yourdomain.com;
        location /.well-known/acme-challenge/ { root /var/www/certbot; }
        location / { return 301 https://$host$request_uri; }
    }

    server {
        listen 443 ssl;
        server_name links.yourdomain.com;

        ssl_certificate     /etc/letsencrypt/live/links.yourdomain.com/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/links.yourdomain.com/privkey.pem;

        location / {
            proxy_pass http://ipgrab:8080;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

The `X-Forwarded-For`/`X-Real-IP` headers above are exactly what `TRUST_PROXY=true` reads to
log the real visitor IP — don't drop them.

**3. `docker-compose.yml`:**

```yaml
services:
  ipgrab:
    build: .
    restart: unless-stopped
    env_file: .env
    ports:
      - "127.0.0.1:8080:8080"
    volumes:
      - ipgrab_data:/data

  nginx:
    image: nginx:alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certbot/conf:/etc/letsencrypt:ro
      - ./certbot/www:/var/www/certbot:ro
    depends_on:
      - ipgrab

volumes:
  ipgrab_data:
```

```bash
docker compose up -d --build
```

**4. Renew the cert periodically** — Certbot certs expire every 90 days. Add a cron job (or a
`certbot/certbot` container running `renew` on a timer) that re-runs `certbot renew` and
reloads nginx (`docker compose exec nginx nginx -s reload`) afterward.

---

## After either setup

Visit `https://links.yourdomain.com/setup` to claim the admin account, then consider turning on
[Conceal Mode](Conceal-Mode) from Settings before sharing any real capture links — the one-time
`/setup` page always shows real IPGrab branding, so do this claim step before anyone else could
possibly hit the domain.

## A note for the live-proxy clone engine specifically

[Clone/Preview and GPS-decoy-clone links](Live-Proxy-Clone-Engine) use a Service Worker, which
requires a secure context — either HTTPS (which both setups above provide) or `localhost` for
local testing. Once you're behind real TLS via nginx or Caddy, the clone engine's normal
Service-Worker path works exactly as it does locally over `http://localhost` — no separate
configuration needed on IPGrab's side.
