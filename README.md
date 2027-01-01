# Dozzle Log Viewer Hub (dozzle-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Dozzle.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/healthcheck` probes the configured upstream Dozzle
  `/healthcheck` endpoint (default `http://127.0.0.1:8080`).
- **Webhook bridge**: `POST /v2/proxy/dozzle-sso/api/webhook` normalizes Dozzle event payloads
  (`type`/`action` or `event` strings; `container`/`user`/`data` blocks):
  - containers: `container-started`/`container-created`/`container-paused`/`container-resumed` (low), `container-stopped`/`container-restarted`/`container-destroyed`/`container-event` (medium), `container-crashed`/`container-error` (high)
  - logs: `log-viewed` (low), `log-event` (medium), `log-error` (high)
  - alerts: `alert-triggered`/`alert-event` (medium), `alert-failed` (high)
  - users / config / auth: `user-*`, `config-updated` (low), `config-error` (high), `login-failed` (high), `login-success` (low), `error`
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=dozzle-sso --name="Dozzle Log Viewer Hub" \
  --adapter=dozzle --upstream=http://127.0.0.1:8080 \
  --repo=https://github.com/yv-meng/dozzle-sso --version=1.0.0
python3 test_deb_local.py dozzle-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/dozzle-sso.sock` | TOS platform proxy |
| `/usr/local/dozzle-sso/data`, `logs` | config + audit logs |
| system user/group `dozzle-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
