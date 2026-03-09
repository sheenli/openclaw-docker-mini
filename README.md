# OpenClaw Docker Minimal

Minimal Docker Compose setup for running OpenClaw in a single container.

This repository was reconstructed from a screenshot and then aligned with the public OpenClaw Docker documentation. The current `docker-compose.yml` was validated locally with:

```bash
docker compose -f docker-compose.yml config
```

Validation date: March 9, 2026.

## Files

- `docker-compose.yml`: inferred single-service Compose definition
- `data/config/openclaw.json`: minimal runtime config for LAN bind
- `.env`: local test configuration
- `.env.example`: template for a fresh setup

## Quick Start

1. Edit `.env` and replace `OPENCLAW_GATEWAY_TOKEN` with a random value.
2. Start the container:

```bash
docker compose up -d
```

3. Check logs:

```bash
docker compose logs -f openclaw
```

4. Stop the stack:

```bash
docker compose down
```

## Environment Variables

- `OPENCLAW_GATEWAY_TOKEN`: required gateway auth token
- `OPENCLAW_GATEWAY_PORT`: host port mapped to container port `18789`
- `OPENCLAW_BRIDGE_PORT`: host port mapped to container port `18790`
- `OPENCLAW_CONFIG_DIR`: persistent config directory on the host
- `OPENCLAW_WORKSPACE_DIR`: persistent workspace directory on the host

## Default Ports

- `18789`: gateway port
- `18790`: bridge port

## Persistent Data

By default, Docker Compose creates these host directories automatically:

- `./data/config`
- `./data/workspace`

## Notes

- The `command` section was inferred from the screenshot and adjusted to match the current image behavior.
- This setup now binds the gateway to `lan` and relies on `data/config/openclaw.json` for the minimal config required to boot.
- The current JSON uses `gateway.controlUi.dangerouslyAllowHostHeaderOriginFallback=true` as a break-glass LAN-friendly default. Replace it with explicit `gateway.controlUi.allowedOrigins` before using this on any network you do not fully trust.
- The placeholder token in `.env` is only for local testing. Replace it before exposing the service to any network you do not fully control.

## References

- OpenClaw Docker docs: <https://docs.openclaw.ai/install/docker>
- OpenClaw repository: <https://github.com/openclaw/openclaw>
