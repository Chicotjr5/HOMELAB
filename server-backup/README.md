# Sistema de Backups (`server-backup`)

Sistema automatizado de copias de seguridad cifradas en cliente con **Restic `0.18.1` + Rclone `v1.60.1`** hacia **Google Drive**, con volcados consistentes previos de bases de datos, temporizadores `systemd` y notificaciones por Telegram (incluyendo progreso cada 10%).

> Todos los archivos de configuración incluidos en esta carpeta son plantillas `.example` saneadas sin credenciales, tokens ni rutas personales reales.

## Arquitectura

```text
systemd timers (03:00 diario / dom 04:30 / día 1 05:30)
   │
   ▼
backup.sh (bloqueo flock)
   ├── 1. Comprueba espacio libre en /opt
   ├── 2. Prepara volcados consistentes en /opt/server-backup/staging/
   │      ├── Immich:     pg_dumpall  -> staging/immich/immich-db.sql.gz
   │      ├── Joplin:     pg_dump -Fc -> staging/joplin/joplin-db.dump
   │      ├── Nextcloud:  occ maintenance:mode --on (restaurado con trap EXIT)
   │      └── SQLite:     sqlite3 .backup (Vaultwarden, Pi-hole, Jellyfin)
   ├── 3. Ejecuta restic backup --json (AES-256 + zstd + --pack-size 64)
   │      └── Transporte Rclone OAuth2 hacia <RCLONE_REMOTE>:<RESTIC_REPO>
   └── 4. Envía notificaciones de inicio, progreso cada 10%, fin o error vía Telegram
```

## Características principales

- **Cifrado en origen**: AES-256-CTR + Poly1305-AES. El proveedor remoto solo almacena blobs cifrados sin nombres de archivo legibles.
- **Compresión y empaquetado**: `--compression auto` (`zstd`) y `--pack-size 64` MiB para reducir peticiones a la API de Google Drive.
- **Política de retención**: `14` snapshots diarios, `8` semanales y `12` mensuales (`restic forget --prune`).
- **Control de concurrencia**: bloqueo exclusivo `flock` en `/run/server-backup.lock`.
- **Seguridad de credenciales**: `/etc/restic/password`, `/etc/restic/notify.env` y `/etc/rclone/rclone.conf` viven fuera del repositorio con permisos `0600 root:root`.
- **Rotación de logs**: `/etc/logrotate.d/server-backup` (30 días en `/opt/server-backup/logs`).

## Temporizadores `systemd`

| Tarea | Programación | Unidad | Acción |
| :--- | :--- | :--- | :--- |
| Backup diario | Diario `03:00` (`+5m` jitter) | `server-backup.timer` | Volcados consistentes en `staging/` + `restic backup` |
| Mantenimiento semanal | Domingos `04:30` | `server-backup-maintenance.timer` | Verifica snapshot reciente (`<48h`), aplica `forget --prune` y chequeo estructural |
| Verificación mensual | Día 1 `05:30` | `server-backup-verify.timer` | Ejecuta `restic check --read-data-subset=10%` |

## Estructura de esta carpeta

```text
server-backup/
├── README.md
├── config/
│   ├── backup.conf.example
│   ├── excludes.txt.example
│   ├── includes.txt.example
│   └── notify.env.example
└── systemd/
    ├── server-backup.service.example
    ├── server-backup.timer.example
    ├── server-backup-maintenance.timer.example
    └── server-backup-verify.timer.example
```

## Qué se excluye del respaldo

- Directorios vivos de PostgreSQL (`/opt/immich/postgres`, `/opt/joplin/data/postgres`) y volcados redundantes, sustituidos por dumps consistentes en `staging/`.
- Cachés y logs regenerables (`/opt/jellyfin/cache`, `/opt/emulador/{cache,logs}`, `/opt/server-backup/logs`).
- Almacenamiento de Docker (`/opt/docker`, definido como `data-root` en `/etc/docker/daemon.json`) y archivo swap (`/opt/swap.img`).

## Recuperación ante desastres

Para restaurar en un host limpio (*bare-metal*) son imprescindibles tres elementos guardados **fuera** del servidor:
1. Kit de recuperación (`SERVER-RECOVERY-KIT.zip`) con scripts, inventarios y listas `includes.txt` / `excludes.txt` (sin secretos).
2. Contraseña del repositorio Restic (`/etc/restic/password`).
3. Acceso al remoto Rclone/Google Drive para autorizar `/etc/rclone/rclone.conf`.

### Restauración granular de ejemplo

```bash
sudo restic -r rclone:<RCLONE_REMOTE>:<RESTIC_REPO> \
  --password-file /etc/restic/password \
  restore latest \
  --target /tmp/restore-test \
  --include "/opt/vaultwarden"
```

### Comprobación de estado

```bash
systemctl list-timers 'server-backup*' --no-pager
journalctl -u server-backup.service -n 50 --no-pager
```
