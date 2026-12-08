# Public downloads

## Career Uttsav Bengaluru 2026 stall layout

- **File (deploy as-is):** `Career-Uttsav-Bengaluru-2026-Stall-Layout.pdf`
- **Canonical URL:** `https://careeruttsav.in/downloads/Career-Uttsav-Bengaluru-2026-Stall-Layout.pdf`

This PDF is the official layout artwork. Do not regenerate, crop, or replace it with a placeholder.

### Deployment

The website repo is static HTML. Ship the entire `downloads/` directory to the production web root so the file is available at `/downloads/Career-Uttsav-Bengaluru-2026-Stall-Layout.pdf` with no authentication.

### Nginx (recommended)

```nginx
location /downloads/ {
    alias /var/www/careeruttsav/downloads/;
    add_header Cache-Control "public, max-age=3600";
}

location ~* ^/downloads/.*\.pdf$ {
    alias /var/www/careeruttsav/downloads/;
    default_type application/pdf;
    add_header Content-Disposition inline;
    add_header X-Content-Type-Options nosniff;
}
```

Adjust `alias` to match your deploy path. `Content-Disposition: inline` lets browsers open the PDF in-tab (users can still save). Ensure `mime.types` includes `application/pdf pdf;` (default on most installs).

### Local verification (after deploy)

```powershell
Invoke-WebRequest -Uri "https://careeruttsav.in/downloads/Career-Uttsav-Bengaluru-2026-Stall-Layout.pdf" -Method Head
```

Expect HTTP 200, `Content-Type: application/pdf`, and a body size matching the committed file (~761 KB as of finalisation).