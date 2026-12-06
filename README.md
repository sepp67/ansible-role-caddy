# Ansible Role Caddy

Reusable Ansible roles for installing and configuring
a native Caddy reverse proxy on Debian.

## Roles

- caddy_install: native Caddy installation and systemd service.
- caddy_configure: configuration generation, validation,
  reload and automatic rollback.

## Design principles

- Native Caddy installation.
- Ansible and Jinja2 only.
- One generated Caddyfile.
- Local YAML publication files.
- No centralized backend inventory.
- No custom Python scripts.
