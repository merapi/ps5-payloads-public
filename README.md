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
| ELF State Notifier (`ps5-cluster-elf-notifier.elf`) | v1.0.0 | Monitoring & Debugging | Broadcasts a UDP `ELF1-LOADED` packet on port 4210 when loaded. |

## Updating a Payload

Copy the newly built `.elf` into `payloads/`, recalculate its SHA-256 checksum, and update `checksum`, `version`, and `last_update` in `payloads.json`:

```bash
shasum -a 256 payloads/ps5-cluster-elf-notifier.elf
```
