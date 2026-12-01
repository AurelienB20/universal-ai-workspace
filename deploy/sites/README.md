# Other sites on the same server

The Caddyfile imports every `*.caddy` file in this folder, so another project can be served
by the same Caddy (same ports 80/443, its own certificate) without changing this repository.
The `*.caddy` files are server-specific and ignored by git. With no file, nothing else is served.

The other project's web container joins the `uaw_edge` Docker network (declared `external`
in its own compose file), so Caddy reaches it by container name. Its API stays on its own
network.

Example, `agentflow.caddy`:

```
{$AGENTFLOW_DOMAIN:agentflow.example.com} {
	@compressible not path /api/workflows/*/events
	encode @compressible zstd gzip
	header {
		Strict-Transport-Security "max-age=31536000"
		-Server
	}
	reverse_proxy agentflow-web:80
}
```

An app can also be served under a path of this site's domain (no extra domain needed):
the site block imports every `*.route` file of this folder. Example, `analyst.route`
(the app itself must be built with the same base path):

```
handle /analyst* {
	reverse_proxy eaa-web:3000
}
```

After adding or changing a file:

```bash
docker compose -f docker-compose.prod.yml exec caddy caddy validate --config /etc/caddy/Caddyfile
docker compose -f docker-compose.prod.yml exec caddy caddy reload --config /etc/caddy/Caddyfile
```
