# Homelab

Repositorio con la documentación y configuración saneada de mi homelab: un servidor que ejecuta servicios autoalojados, mayoritariamente de código abierto, para sustituir a servicios de pago o en la nube de terceros.

Cada servicio o subsistema tiene su propia carpeta con un `README.md` y sus ficheros `docker-compose.yml` o plantillas `.example` con todos los datos sensibles ofuscados.

---

## Hardware

| Componente | Detalle |
|---|---|
| Equipo | Portátil HP 15s-eq1xxx |
| CPU | AMD Ryzen 7 4700U (8C/8T, Radeon VA-API) |
| RAM | 32 GB DDR4 (30 GiB utilizables) + 8 GiB swap (`/opt/swap.img`) |
| Almacenamiento | SSD NVMe 1 TB (953,9 GiB: 75 GiB `/` + 300 GiB `/opt` + 576,8 GiB `/data`) |
| Sistema operativo | Ubuntu 26.04.1 LTS |
| Motor de contenedores | Docker (`data-root: /opt/docker`) + Docker Compose |
| Red | Ethernet en LAN (`<LAN_IP>`) + malla privada Tailscale (`<TAILSCALE_IP>`) |

El portátil está encendido 24/7. El arranque de los contenedores es automático gracias a las políticas `restart: always / unless-stopped`. Al mover `data-root` de Docker (`/opt/docker`) y el archivo swap (`/opt/swap.img`) a la partición `/opt`, la partición raíz `/` se mantiene holgada (~56% de uso).

## Software (6 stacks Docker Compose · 10 contenedores)

| Servicio | Versión / Imagen | Función | Sustituye a |
|---|---|---|---|
| [Immich](immich/) | `v4` (`postgres:19-vectorchord1.5.0` + `valkey:9.2.2`) | Foto y vídeo personal con IA (búsqueda, caras, lugares) | Google Photos, iCloud Fotos |
| [Jellyfin](jellyfin/) | `12.4` | Streaming de películas, series y música | Netflix, Plex Pass, Spotify |
| [Nextcloud](nextcloud/) | `35.0.4` | Nube de archivos, calendario y sincronización | Google Drive, Dropbox, OneDrive |
| [Vaultwarden](vaultwarden/) | `1.38.0` | Servidor no oficial de Bitwarden para contraseñas | Google Passwords, gestores de pago |
| [Joplin Server](joplin/) | `3.8.1` (`postgres:15`) | Sincronización de notas cifradas E2EE | Evernote, Notion (sincronización) |
| [Pi-hole](pi-hole/) | `2026.12.0` | DNS con bloqueo de anuncios y rastreadores | NextDNS de pago, OpenDNS |
| [Portfolio Astro](blog-astro/) | Astro 7 + Tailwind CSS v4 (estático en nginx) | Web pública con Cloudflare Tunnel, `/retro-games/` y demo `/bikeme/` | Hosting WordPress de pago, Medium |

## Automatización, Backups y Bot de Telegram

| Subsistema | Carpeta | Función |
|---|---|---|
| **Backups cifrados** | [server-backup/](server-backup/) | Copias diarias incrementales con **Restic `0.18.1` + Rclone `v1.60.1`** hacia Google Drive (AES-256 + `zstd`), dumps consistentes previos (`pg_dumpall`, `pg_dump -Fc`, `sqlite3 .backup`, modo mantenimiento Nextcloud), retención `14d/8w/12m` y progreso cada 10% por Telegram |
| **Actualizador Docker** | [docker-updater/](docker-updater/) | Comprobación semanal (domingos `08:00`), aviso con enlaces a *releases* y botones inline en Telegram, backup local verificado previo (2 copias / 30 días), healthcheck y rollback automático vía socket IPC aislado |
| **Bot de Telegram** | [telegram-bot/](telegram-bot/) | Servicio `agy-telegram-guard.service` (con endurecimiento `systemd`): alertas y 2FA en tiempo real para sesiones remotas, creación controlada de sesiones en `tmux` (límite `2 + 1` con clave) e interfaz de control para `docker-updater` (`/check`, `/status`, `/backups`, `/update`) |

## Servicios de usuario (`systemd --user`)

| Servicio | Estado | Descripción |
|---|---|---|
| [Syncthing](syncthing/) | Activo (`v1.29.5`) | Sincronización P2P continua de carpetas (bóvedas, música, vídeo, ISOs y documentación) |
| **Retro Games** | Activo | Arcade web en Node.js puro en `127.0.0.1:3000`, publicado en `/retro-games/` vía nginx |
| **BikeMe** | Activo | Panel privado GPX en Python accesible únicamente por `<TAILSCALE_IP>:8090` |
| **Emulador Headless** | Bajo demanda | Sesión virtual Sway + Sunshine (`VA-API`) para streaming con Moonlight por Tailscale |

## Acceso y Tailscale

El servidor, mi PC de sobremesa y mi móvil están unidos a la misma *tailnet* (red privada de [Tailscale](tailscale/), servicio gratuito hasta 3 usuarios / 100 dispositivos). No hay puertos abiertos en el router: los servicios privados son accesibles dentro de la LAN y la tailnet (el firewall UFW está desactivado provisionalmente en red local de confianza). `tailscale serve` no mantiene reglas activas actualmente y `tailscale funnel` está retirado. La única exposición a Internet es `https://<DOMAIN>` a través de Cloudflare Tunnel hacia nginx en loopback (`127.0.0.1:80`).

Administro el servidor desde mi PC y mi móvil mediante conexión SSH.

```text
 [Móvil Android] ─┐
 [PC sobremesa ] ─┼── Tailnet (WireGuard) ──> Servidor Ubuntu ──> contenedores y servicios
 [Otros equipos] ─┘
```

Además uso certificados TLS de Tailscale (`*.<TAILNET>.ts.net`) para exponer con HTTPS privado servicios concretos (p. ej. Vaultwarden). Detalles en [tailscale/README.md](tailscale/).

## Publicación en Internet: Cloudflare Tunnel

El dominio `<DOMAIN>` está gestionado en Cloudflare y el tunnel `<TUNNEL_NAME>` se ejecuta desde el propio servidor:

- `cloudflared` corre como servicio systemd (`/etc/cloudflared/config.yml`) y mantiene una **conexión saliente** al edge de Cloudflare: no hay puertos abiertos ni reenviados en el router.
- El ingress enruta `<DOMAIN>` y `www.<DOMAIN>` al nginx local del host (`127.0.0.1:80` y `[::1]:80`), que sirve el `dist/` del portfolio Astro, la demo estática `/bikeme/` y hace proxy a `/retro-games/` (`127.0.0.1:3000`) con cabeceras de seguridad y política CSP estricta.
- El registro DNS del dominio queda *proxied* (nube naranja): Cloudflare termina el **TLS en su edge**, resuelve la caché y oculta la IP real del servidor.

```text
 [Visitantes] ──> https://<DOMAIN> ──> Cloudflare edge (TLS/DNS)
                                            │  tunnel saliente <TUNNEL_NAME>
                                            ▼
                       [Servidor] nginx (loopback) ──> portfolio Astro (dist/) + /bikeme/ + /retro-games/
```

La configuración saneada (vhost nginx + `config.yml` del tunnel) está documentada en [blog-astro/](blog-astro/).

## Estructura del repositorio

```text
homelab/
├── README.md          <- este archivo
├── .gitignore
├── immich/            ├── nextcloud/       ├── joplin/
├── jellyfin/          ├── vaultwarden/     ├── pi-hole/
├── blog-astro/        ├── syncthing/       ├── tailscale/
├── server-backup/     ├── docker-updater/  └── telegram-bot/
```

## Cómo desplegar un servicio

1. Clonar este repositorio en el servidor (o copiar solo la carpeta del servicio) dentro de `/opt/<servicio>`.
2. Si la carpeta incluye `.env.example`, copiarlo a `.env` (`chmod 600`) y rellenar secretos, IPs y dominios.
3. Levantar el servicio:

   ```bash
   docker compose up -d
   ```

4. Seguir los pasos de primer arranque descritos en el `README.md` de cada servicio.

## Aviso sobre datos ofuscados

Las contraseñas, tokens, Chat IDs, IPs reales, nombres de equipo/dispositivos, tailnet, dominio, nombre/UUID del tunnel, IDs de Syncthing e identificadores personales han sido sustituidos por marcadores (`${VARIABLES}`, `<LAN_IP>`, `<TAILSCALE_IP>`, `<EQUIPO>`, `<TAILNET>`, `<DOMAIN>`, `<TUNNEL_NAME>`, `<UUID>`, `<USUARIO>`, `<BOT_TOKEN>`, `<CHAT_ID>`, `<RCLONE_REMOTE>`, `<RESTIC_REPO>`, ...). Nunca subas un `.env` real a este repositorio: está excluido en `.gitignore`.

## Registro de cambios

### 2026-12-28

- **Servicios retirados y limpieza del repositorio**:
  - Eliminadas las carpetas obsoletas `actual-budget/` (retirado también del servidor junto a sus reglas huérfanas de `tailscale serve`) y `portainer/` (ya no se ejecuta en el host).
  - Eliminados los `docker-compose.yml` obsoletos de `syncthing/` (consolidado como `systemd --user`) y `blog-astro/` (servido directamente por nginx en loopback).
- **Nuevos subsistemas documentados con plantillas saneadas**:
  - [server-backup/](server-backup/): sistema de copias cifradas con Restic + Rclone hacia Google Drive, dumps consistentes previos, retención `14d/8w/12m`, timers `systemd` y notificaciones Telegram.
  - [docker-updater/](docker-updater/): comprobación semanal automatizada de actualizaciones Docker, backup local verificado previo, rollback automático y comunicación IPC aislada.
  - [telegram-bot/](telegram-bot/): bot unificado de Telegram para verificación 2FA de sesiones remotas, creación controlada de sesiones `tmux` (`2 + 1`) e interfaz de control para `docker-updater`.
- **Actualizaciones de versiones reflejadas en Compose y READMEs** (6 stacks activos, 10 contenedores):
  - Immich actualizado a `v4` (`postgres:19-vectorchord1.5.0` + `valkey:9.2.2`), volumen `./cache:/cache` y variable `DB_POSTGRES_PASSWORD`.
  - Nextcloud actualizado a `35.0.4`.
  - Joplin Server actualizado a `3.8.1` (`postgres:15`).
  - Vaultwarden actualizado a `1.38.0`.
  - Pi-hole actualizado a `2026.12.0` (y corregido comentario del puerto 80 reservado a nginx).
  - Jellyfin se mantiene en `12.4`.
- **Almacenamiento**: documentada la migración de `data-root` de Docker a `/opt/docker` y del archivo swap de 8 GiB a `/opt/swap.img` (excluidos de Restic), aliviando la partición raíz `/` (~56% de uso).

### 2026-12-09

- Actualizaciones aplicadas en producción (Immich `v3`, Nextcloud `35.0.3`, Jellyfin `12.4`, Vaultwarden `1.37.5`, Pi-hole `2026.11.0`, Joplin `3.7.6`).
- Sistema de backups cifrados automatizado con **Restic + Rclone** hacia Google Drive y notificaciones por Telegram.
- Cockpit deshabilitado (`cockpit.socket` inactivo) y `/opt/portainer` eliminado del servidor.
- Syncthing consolidado como servicio `systemd --user`.
- Nginx endurecido escuchando solo en loopback (`127.0.0.1:80` / `[::1]:80`) con CSP estricta, bloqueo de archivos ocultos, demo `/bikeme/` y proxy `/retro-games/` sin `sub_filter`.
- Especificaciones de hardware corregidas (SSD NVMe 1 TB / `953,9 GiB` y Ubuntu `26.04.1 LTS`).

### 2026-11-01

- Revisión del estado del servidor frente a este repositorio (Syncthing en el host, Cockpit inactivo pendiente, revisión de UFW).

### 2026-10-10

- Eliminado Portainer del servidor y el antiguo script `bw-backup.sh` (credenciales rotadas).
- Secretos de Pi-hole, Joplin, Nextcloud e Immich migrados a ficheros `.env` (`600`).
- Eliminados AdGuard Home y el contenedor `astro-blog-1`.
- Retirado Tailscale Funnel.
