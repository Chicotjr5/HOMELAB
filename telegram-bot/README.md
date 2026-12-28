# Bot de Telegram: Guardia 2FA y Automatización (`agy-telegram-guard`)

Servicio unificado en Python (`agy-telegram-guard.service`) que reutiliza el mismo bot de Telegram de las alertas de [server-backup/](../server-backup/) para:

1. **Verificación en dos pasos (2FA) en tiempo real** para sesiones de acceso remoto de la CLI de desarrollo (Antigravity Remote Control).
2. **Creación controlada de sesiones** bajo demanda en `tmux` con directorio bloqueado y límite `2 + 1` con contraseña adicional.
3. **Interfaz de control para [docker-updater/](../docker-updater/)**: comprobar, listar backups y actualizar contenedores Docker sin exponer el socket de Docker al bot.

> Todos los archivos de esta carpeta son plantillas `.example` saneadas sin tokens, Chat IDs ni contraseñas.

## Arquitectura

```text
Bot de Telegram (/etc/restic/notify.env · 0600 root:root)
   ├── sendMessage desde /opt/server-backup (solo notificaciones salientes)
   └── getUpdates / callbacks (solo TELEGRAM_CHAT_ID autorizado)
          │
          ▼
agy-telegram-guard.service (root, sandbox strict)
   ├── /run/agy-telegram-guard/guard.sock (0660, validado con SO_PEERCRED)
   │      └── hook.py (hooks PreInvocation y PreToolUse, hooks.json con chattr +i)
   ├── systemd-run --user + tmux (sesiones aisladas como <USUARIO>, solo en /opt)
   └── /run/docker-updater/updater.sock (0600 root:root)
          └── docker-updater-worker.service
```

## Seguridad y aislamiento

- **Endurecimiento `systemd`**: `ProtectSystem=strict`, `ProtectHome=read-only`, `PrivateTmp=yes` y `NoNewPrivileges=yes`.
- **Autorización estricta**: únicamente procesa comandos y botones cuyo `chat.id` coincida exactamente con `TELEGRAM_CHAT_ID`.
- **Credenciales compartidas**: lee `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` y la opcional `GUARD_EXTRA_SESSION_PASSWORD` desde `/etc/restic/notify.env` (`0600 root:root`).
- **Hooks inmutables**: `~/.gemini/config/hooks.json` se protege con `chattr +i` para evitar desactivación accidental.
- **Verificación única de 60 minutos**: cada sesión remota solicita confirmación una vez (`GUARD_AUTH_TTL_SECONDS=3600`). Reconexiones breves conservan el permiso vigente; al caducar se revoca automáticamente.
- **Modo seguro ante fallos**: si el demonio está caído, `hook.py` aplica *fail-open* en sesiones locales sin Remote Control y *fail-closed* (bloqueo preventivo) si Remote Control está activo.
- **Límite de sesiones `2 + 1`**: hasta 2 sesiones simultáneas sin clave; la 3.ª requiere contraseña (comparación constante con `hmac.compare_digest` y bloqueo temporal tras varios fallos); máximo absoluto de 3.

## Comandos disponibles

### Sesiones y seguridad 2FA

| Comando | Alias | Acción |
| :--- | :--- | :--- |
| `/sesion` | `/sesión` | Crea una nueva sesión remota en `/opt` dentro de `tmux` (nace bloqueada) |
| `/continue [id]` | `/continuar` | Lista conversaciones recientes o reabre una por UUID/prefijo o `last` |
| `/cancelar` | — | Cancela la solicitud pendiente de 3.ª sesión |
| `/autorizar [pid]` | `/ok` | Autoriza la sesión remota durante 60 minutos |
| `/bloquear [pid]` | — | Revoca la autorización actual y aborta turnos en espera |
| `/cortar [pid]` | `/matar` | Bloquea y cierra el proceso remoto |
| `/estado` | — | Muestra sesiones activas, contador sobre `2 (+1 máx. 3)` y tiempo restante |

### Automatización Docker (`docker-updater`)

| Comando | Acción |
| :--- | :--- |
| `/check` | Lanza una comprobación manual de actualizaciones Docker vía IPC |
| `/status` | Estado de los 10 contenedores, pendientes y último backup local verificado |
| `/backups` | Lista las copias locales pre-actualización verificadas por contenedor |
| `/update <nombre\|all>` | Backup local verificado + actualización + healthcheck/rollback |

### Ayuda

| Comando | Alias | Acción |
| :--- | :--- | :--- |
| `/ayuda` | `/help`, `/start` | Muestra el resumen de comandos |

## Estructura de esta carpeta

```text
telegram-bot/
├── README.md
├── agy-telegram-guard.service.example
└── hooks.json.example
```

## Comprobación de estado

```bash
systemctl status agy-telegram-guard.service
journalctl -u agy-telegram-guard.service -n 50 --no-pager
```
