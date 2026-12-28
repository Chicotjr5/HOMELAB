# Actualizaciones Docker Automáticas (`docker-updater`)

Sistema semanal automatizado que revisa actualizaciones de los **10 contenedores Docker** del homelab cada **domingo a las 08:00 (`Europe/Madrid`)**, envía un resumen por el bot de Telegram ([telegram-bot/](../telegram-bot/)) con enlaces a las *releases* oficiales y botones inline, ejecuta un **backup local verificado** previo a cada cambio y aplica **rollback automático** si la comprobación de salud falla.

> Todos los archivos de esta carpeta son plantillas `.example` saneadas sin credenciales, tokens ni datos personales.

## Arquitectura

```text
docker-updater-check.timer (Dom 08:00 Europe/Madrid)
   │
   ▼
check-updates.sh (HEAD digest + GitHub Releases)
   ├── Guarda estado en /opt/docker-updater/state/state.json
   └── Envía informe + botones inline por Telegram
          │
          ▼ (pulsación o comando /update)
agy-telegram-guard.service (sandbox strict, sin acceso directo a Docker)
   │  IPC JSON vía /run/docker-updater/updater.sock (0600 root:root)
   ▼
docker-updater-worker.service (root)
   └── update-container.sh
          ├── 1. backup-container.sh (retención 2 copias / 30 días, verificación)
          ├── 2. docker compose pull && docker compose up -d (nunca down -v)
          └── 3. Healthcheck / sonda HTTP-CLI (rollback automático si falla)
```

## Separación de privilegios

El bot de Telegram ([telegram-bot/](../telegram-bot/)) corre con `ProtectSystem=strict`, `ProtectHome=read-only` y `NoNewPrivileges=yes`, sin acceso directo al socket de Docker. Todas las operaciones de actualización se delegan mediante un socket Unix local (`/run/docker-updater/updater.sock`, `0600 root:root`) a `docker-updater-worker.service`, que valida cada petición contra una lista blanca cerrada y ejecuta los scripts sin `shell=True`.

## Comandos en Telegram

| Comando | Acción |
| :--- | :--- |
| `/check` | Lanza una comprobación manual bajo demanda y envía el informe |
| `/status` | Estado de los 10 contenedores, actualizaciones pendientes y último backup verificado |
| `/backups` | Lista las copias locales verificadas por contenedor |
| `/update <nombre>` | Ejecuta backup local verificado + actualización + comprobación de salud |
| `/update all` | Actualiza contenedores con `include_in_all: true` (pide confirmación previa en saltos `major` o BDs excluidas) |

Además, el informe semanal incluye botones inline para actualizar un contenedor concreto, actualizar todo o posponer (`No actualizar`).

## Backup local pre-actualización

- **Control de espacio**: exige al menos `max(2 × tamaño estimado, 2 GB)` libres en `/opt` antes de iniciar; si no hay margen, aborta y notifica.
- **Consistencia**: `pg_dumpall` (Immich Postgres), `pg_dump -Fc` (Joplin DB), `occ maintenance:mode --on` + `sqlite3 .backup` (Nextcloud) y `sqlite3 .backup` (Vaultwarden, Pi-hole, Jellyfin). Excluye bibliotecas multimedia pesadas y cachés.
- **Verificación**: valida código de salida, tamaño coherente, `zstd -t`, `tar --zstd -tf`, `pg_restore --list` y `PRAGMA integrity_check`.
- **Retención**: máximo `2` copias locales y `30` días en `/opt/docker-updater/backups/` (excluido de [server-backup/](../server-backup/) para no duplicar peso en Restic).

## Estructura de esta carpeta

```text
docker-updater/
├── README.md
├── config/
│   └── containers.json.example
└── systemd/
    ├── docker-updater-check.service.example
    ├── docker-updater-check.timer.example
    └── docker-updater-worker.service.example
```

## Comprobación de estado

```bash
systemctl status docker-updater-worker.service
systemctl list-timers docker-updater-check.timer --no-pager
journalctl -u docker-updater-check.service -n 50 --no-pager
```
