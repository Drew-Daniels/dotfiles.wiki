# Secrets Management

## Exporting secrets as environment variables

The following exports secrets to `~/.env` and `~/.env.fish`

```bash
cd ~ || exit
./scripts/export_secrets
```

`mise` handles loading the secrets in `~/.env` and `fish` sources secrets in `~/.env.fish`
