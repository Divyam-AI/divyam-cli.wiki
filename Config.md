# Manage CLI Configuration

The `divyam config` command lets you save named connection profiles (configs) so you don't need to pass `--endpoint`, `--username`, `--password`, `--api-token`, `--org-id`, or `--service-account-id` on every command.

Once a config is set and activated with `divyam config use`, the CLI picks up all stored values automatically for subsequent commands.

## Table of Contents

- [Set a Config](#set-a-config)
- [Activate a Config](#activate-a-config)
- [View Active Config](#view-active-config)
- [View a Config](#view-a-config)
- [Update a Config](#update-a-config)
- [List All Configs](#list-all-configs)
- [Delete a Config](#delete-a-config)

---

## Set a Config

Create a named config with your connection details:

```bash
divyam config set \
  -c <config-name> \
  -e <divyam-endpoint> \
  -o <divyam-org-id> \
  -s <divyam-sa-id> \
  -t <divyam-api-token> \
  -u <divyam-username> \
  -p <divyam-password>
```

| Flag | Env Variable | Description |
|------|-------------|-------------|
| `-c` | — | Config name (required) |
| `-e` | `DIVYAM_ENDPOINT` | Divyam endpoint URL |
| `-o` | `DIVYAM_ORG_ID` | Organization ID |
| `-s` | `DIVYAM_SA_ID` | Service account ID |
| `-t` | `DIVYAM_API_TOKEN` | Service account API token |
| `-u` | `DIVYAM_USER` | Username |
| `-p` | `DIVYAM_PASSWORD` | Password |

You can omit any flag whose value is already set as an environment variable.

---

## Activate a Config

Make a config the active one. Once activated, its values are automatically applied to all subsequent commands — you no longer need to pass connection flags explicitly.

```bash
divyam config use -c <config-name>
```

---

## View Active Config

```bash
divyam config current
```

## View a Config

Inspect the stored values for a specific config:

```bash
divyam config get -c <config-name>
```

---

## Update a Config

To change a single value, first unset the specific flag, then set it again:

```bash
# Unset the field you want to change (pass the flag with no value)
divyam config unset -c <config-name> -e

# Set the new value
divyam config set -c <config-name> -e <new-endpoint>
```

You can pass multiple flags to `unset` in one call:

```bash
divyam config unset -c <config-name> -t -u -p
```

---

## List All Configs

Show all saved configs and which one is currently active:

```bash
divyam config ls
```

---

## Delete a Config

Remove a config permanently:

```bash
divyam config delete -c <config-name>
```

> **Note:** You cannot delete the currently active config. Switch to a different config first with `divyam config use <other-config-name>`, then delete the one you want to remove.
