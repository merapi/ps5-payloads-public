# Merapi PS5 Payloads

Custom payload repository for [PS5 Payload Manager (PLDMGR)](https://github.com/itsPLK/ps5-payload-manager).

## Adding to PS5 Payload Manager

1. Open the **Payload Manager** web dashboard.
2. Go to **Settings** → enable **Multiple Payload Sources** → **Manage Sources** → **Add Source**.
3. Paste the raw manifest URL:

```text
https://raw.githubusercontent.com/merapi/ps5-payloads-public/main/payloads.json
```

## Included Payloads

| Payload | Version | Category | Description |
| :--- | :--- | :--- | :--- |
| ELF State Notifier (`ps5-cluster-elf-notifier.elf`) | v1.0.2 | Monitoring & Debugging | Broadcasts UDP `ELF1-LOADED` on port 4210 when autoload starts. |
| Linux Failed Notifier (`ps5-cluster-linux-failed.elf`) | v1.0.1 | Monitoring & Debugging | Place after PS5 Linux in Autoload; broadcasts UDP `LINUX-FAILED` if Linux loader returns to OrbisOS. |

## Updating a Payload

Copy the newly built `.elf` into `payloads/`, recalculate its SHA-256 checksum, and update `checksum`, `version`, and `last_update` in `payloads.json`:

```bash
shasum -a 256 payloads/*.elf
```
