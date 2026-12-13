# Deploying StockPulse

StockPulse runs on one Ubuntu server with Docker Compose, nginx and cron. Every push to `main` runs the checks, builds an image tagged with the commit, pushes it to GitHub Container Registry and restarts the app on the server.

## Files here

| File | What it is |
|---|---|
| `setup-server.sh` | Installs Docker, creates `/opt/stockpulse` and opens ports 22, 80 and 443 |
| `nginx-stockpulse.conf` | nginx site that forwards to the app on port 8000, with buffering off so AI answers stream |
| `crontab.txt` | The scheduled data jobs |

## First-time setup

1. **Point the domain at the server.** Add an A record for `stockpulse.hiteshsadhwani.com` with the server's IP.

2. **Prepare the server.**

   ```bash
   bash deploy/setup-server.sh
   ```

3. **Let the server pull images.** Create a GitHub token with `read:packages` and log in:

   ```bash
   echo "<token>" | docker login ghcr.io -u hitesh07082002 --password-stdin
   ```

4. **Add the settings.** Copy [`.env.production.example`](../.env.production.example) to `/opt/stockpulse/.env` and fill it in. Generate the secret key with:

   ```bash
   python3 -c "import secrets; print(secrets.token_urlsafe(50))"
   ```

5. **Set up nginx and HTTPS.**

   ```bash
   sudo cp deploy/nginx-stockpulse.conf /etc/nginx/sites-available/stockpulse.conf
   sudo ln -s /etc/nginx/sites-available/stockpulse.conf /etc/nginx/sites-enabled/
   sudo nginx -t && sudo systemctl reload nginx
   sudo certbot --nginx -d stockpulse.hiteshsadhwani.com
   ```

6. **Install the scheduled jobs.**

   ```bash
   crontab deploy/crontab.txt
   ```

7. **Add the GitHub secrets** so the deploy workflow can reach the server:

   | Secret | Value |
   |---|---|
   | `DEPLOY_HOST` | Server IP |
   | `DEPLOY_USER` | SSH user, for example `root` |
   | `DEPLOY_SSH_KEY` | Private key of an SSH key pair whose public key is in the server's `~/.ssh/authorized_keys` |

8. **Deploy.** Push to `main`. The workflow copies `docker-compose.yml` to the server, starts the new image, runs migrations and checks `/api/health/`.

9. **Load the data** (once; takes a while):

   ```bash
   docker exec stockpulse-web python manage.py ingest_companies
   docker exec stockpulse-web python manage.py enrich_company_metadata
   docker exec stockpulse-web python manage.py ingest_financials
   docker exec stockpulse-web python manage.py update_prices
   docker exec stockpulse-web python manage.py compute_snapshots
   ```

## Check it works

```bash
curl https://stockpulse.hiteshsadhwani.com/api/health/
docker compose -f /opt/stockpulse/docker-compose.yml ps
docker logs stockpulse-web --tail 50
```

## Roll back

Set `APP_IMAGE_TAG` in `/opt/stockpulse/.env` to an earlier good commit, then:

```bash
cd /opt/stockpulse
docker compose pull web
docker compose up -d
```

Only do this when the newer release's database migrations still work with the older code.

## Back up and restore the database

```bash
docker exec stockpulse-db pg_dump -U stockpulse stockpulse > backup-$(date +%Y%m%d).sql
cat backup.sql | docker exec -i stockpulse-db psql -U stockpulse stockpulse
```
