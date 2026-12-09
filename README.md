# Caddy reverse proxy

This repository contains the reverse proxy configuration for [adrianjanczenia.dev](https://www.adrianjanczenia.dev). Caddy is the HTTP entry point for the portfolio and its administration panel. It receives requests from the site's HTTPS proxy and sends them to the appropriate Go service on the internal Docker network.

## How it fits into the site

The portfolio front end and the admin panel are separate applications served under one domain. Caddy sends `/admin` and its subpaths to `admin-service:8084`, while the remaining paths on `www.adrianjanczenia.dev` go to `frontend-service:8080`. It preserves the request path, so the admin application receives its `/admin` prefix. Requests for `adrianjanczenia.dev` redirect to the corresponding HTTPS address with `www`; unknown hostnames receive a 404 response.

The Caddy container listens on HTTP port 80. HTTPS is terminated by the proxy in front of it, which is NetBird in the production setup. Caddy does not issue certificates. Keeping the routing here gives the two applications a shared entry point without exposing their own ports to visitors.

## Response handling

Caddy compresses responses, adds common security headers, and applies a short public cache lifetime to portfolio static assets. Admin pages and API responses retain the admin service's `no-store` policy, and admin responses use a stricter referrer policy.

The configuration also handles client addresses for the admin login limit. It accepts forwarded client IPs only from proxies covered by `NETBIRD_PROXY_CIDRS`, then passes the resolved address to the admin service in `X-Admin-Client-IP`. Access logs are written inside the container; the `token` query parameter is redacted and the request's `Referer` header is omitted.

## Repository contents

- [`Caddyfile`](Caddyfile) defines the routes, response headers, proxy trust, and access logging.
- [`Dockerfile`](Dockerfile) packages that configuration with Caddy.
- [GitHub Actions](.github/workflows/) validate the configuration and publish a Docker image when a release is created.

The production Docker Compose configuration lives in the companion `adrianjanczenia.dev_tools` repository.
