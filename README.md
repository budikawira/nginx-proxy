# nginx proxy + automatic Let's Encrypt

## First run (on the VPS)
```
git pull
cp .env.example .env      # set LETSENCRYPT_EMAIL
docker compose up -d
```
DNS A/AAAA records for each domain must point at the VPS, ports 80/443 open.

## Add a site
The site stack in `docker/<site>/compose.yml` must join the proxy network. It does not need to publish ports:
```yaml
services:
  app:
    image: myapp
    container_name: mysite-app
    networks: [proxy]
networks:
  proxy:
    external: true
```
Then:
```
python3 proxysite.py add example.com --upstream mysite-app:3000   # add --websocket / --staging if needed
python3 proxysite.py remove example.com
python3 proxysite.py list
```
`add` requests the certificate (webroot challenge), writes `conf.d/example.com.conf`, and reloads nginx.
Renewal is automatic: the certbot container tries twice daily and nginx reloads every 6h.

Hand-written config also works: drop any `conf.d/<name>.conf` and run `python3 proxysite.py reload`.

## Git
`data/` (certs/keys), `.env` and generated `conf.d/*.conf` are ignored. Edit `.gitignore` if you want site configs versioned.
