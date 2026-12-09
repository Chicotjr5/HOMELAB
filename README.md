# Homelab

Repositorio con la documentación y configuración de mi homelab: un servidor que ejecuta servicios autoalojados, mayoritariamente de código abierto, para sustituir a servicios de pago o en la nube de terceros.

Cada servicio tiene su propia carpeta con un `README.md` (qué es, para qué lo uso y cómo instalarlo) y su `docker-compose.yml` con los datos sensibles ofuscados.

---

## Hardware

| Componente | Detalle |
|---|---|
| Equipo | Portátil HP 15s-eq1xxx |
| CPU | AMD Ryzen 7 4700U (8C/8T, Radeon VA-API) |
| RAM | 32 GB DDR4 (30 GiB utilizables) + 8 GiB swap |
| Almacenamiento | SSD NVMe 1 TB (953,9 GiB: 75 GiB `/` + 300 GiB `/opt` + 576,8 GiB `/data`) |
| Sistema operativo | Ubuntu 26.04.1 LTS |
| Motor de contenedores | Docker + Docker Compose |
| Red | Wi-Fi/Ethernet en LAN (`<LAN_IP>`) + malla privada Tailscale (`<TAILSCALE_IP>`) |

El portátil está encendido 24/7. El arranque de los contenedores es automático gracias a las políticas `restart: always / unless-stopped`.

## Software

| Servicio | Función | Sustituye a |
|---|---|---|
| [Immich](immich/) | Foto y vídeo personal con IA (búsqueda, caras, lugares) | Google Photos, iCloud Fotos |
| [Jellyfin](jellyfin/) | Streaming de películas, series y música | Netflix, Plex Pass, Spotify |
| [Nextcloud](nextcloud/) | Nube de archivos, calendario y sincronización | Google Drive, Dropbox, OneDrive |
| [Syncthing](syncthing/) | Sincronización continua P2P de carpetas y bóvedas | Dropbox, Sync.com |
| [Vaultwarden](vaultwarden/) | Servidor no oficial de Bitwarden para contraseñas | Google Passwords |
| [Joplin Server](joplin/) | Sincronización de notas cifradas E2EE | Evernote, Notion (sincronización) |
| [Actual Budget](actual-budget/) | Presupuestos con sincronización bancaria automática | YNAB, Mint, MoneyControl |
| [Pi-hole](pi-hole/) | DNS con bloqueo de anuncios y rastreadores | NextDNS de pago, OpenDNS |
| [Portfolio Astro](blog-astro/) | Portfolio estático (Astro 7 + Tailwind CSS v4) con nginx + Cloudflare Tunnel, `/retro-games/` y demo `/bikeme/` | Hosting WordPress de pago, WordPress.com, Medium |

Además de los contenedores Docker Compose, en el host corren servicios de usuario (`systemd --user`) para **Syncthing**, **Retro Games** (Node.js en loopback), **BikeMe** (panel GPX en Python accesible por Tailscale) y un **Emulador Headless** (Sway + Sunshine VA-API), junto con copias cifradas automatizadas mediante **Restic + Rclone** hacia Google Drive.

La accesibilidad remota privada y entre dispositivos se resuelve con [Tailscale](tailscale/) (servicio gratuito hasta 3 usuarios / 100 dispositivos), que sustituye al port-forwarding del router y a una VPN tradicional. Lo único publicado en Internet abierto es el portfolio y sus demos asociadas, a través de un [Cloudflare Tunnel](blog-astro/) (ver más abajo).

## Acceso y Tailscale

El servidor, mi PC de sobremesa y mi móvil están unidos a la misma *tailnet* (red privada de Tailscale). No hay puertos abiertos en el router: los servicios privados son accesibles dentro de la LAN y la tailnet (el firewall UFW está desactivado provisionalmente en red local de confianza). **Actual Budget** escucha solo en loopback y se publica con HTTPS interno mediante `tailscale serve`, mientras que `tailscale funnel` está retirado. La única exposición a Internet es `https://<DOMAIN>` a través de Cloudflare Tunnel hacia nginx en loopback (`127.0.0.1:80`).
Administro el servidor desde mi PC y mi móvil usando una conexión SSH.
```
 [Móvil Android] ─┐
 [PC sobremesa ] ─┼── Tailnet (WireGuard) ──> Servidor Ubuntu ──> contenedores
 [Otros equipos] ─┘
```

Además uso `tailscale serve`/`funnel` y certificados TLS de Tailscale (`*.<tailnet>.ts.net`) para exponer con HTTPS algún servicio concreto (p. ej. Vaultwarden). Detalles en [tailscale/README.md](tailscale/).

## Publicación en Internet: Cloudflare Tunnel

Compré el dominio `<DOMAIN>` en Cloudflare (registrador + DNS al coste) y creé el tunnel `<TUNNEL_NAME>` desde el propio servidor:

- `cloudflared` corre como servicio systemd (`/etc/cloudflared/config.yml`) y hace una **conexión saliente** al edge de Cloudflare: no hay puertos abiertos ni reenviados en el router.
- El ingress enruta `<DOMAIN>` y `www.<DOMAIN>` al nginx local del host (`127.0.0.1:80` y `[::1]:80`), que sirve el `dist/` del portfolio Astro, la demo estática `/bikeme/` y hace proxy a `/retro-games/` (`127.0.0.1:3000`) con cabeceras de seguridad y política CSP estricta.
- El registro DNS del dominio queda *proxied* (nube naranja): Cloudflare termina el **TLS en su edge**, resuelve la caché y oculta la IP real del servidor.

```
 [Visitantes] ──> https://<DOMAIN> ──> Cloudflare edge (TLS/DNS)
                                            │  tunnel saliente <TUNNEL_NAME>
                                            ▼
                       [Servidor] nginx (loopback) ──> portfolio Astro (dist/) + /bikeme/ + /retro-games/
```

La configuración completa (vhost nginx + `config.yml` del tunnel) está documentada en [blog-astro/](blog-astro/).

## Estructura del repositorio

```
homelab/
├── README.md          <- este archivo
├── .gitignore
├── pi-hole/           ├── immich/          ├── jellyfin/
├── nextcloud/         ├── joplin/          ├── vaultwarden/
├── actual-budget/     ├── portainer/       ├── blog-astro/
├── syncthing/         └── tailscale/
```

La carpeta `blog-astro/` incluye además copias ofuscadas del vhost de nginx (`nginx-site.conf`) y de la configuración del tunnel (`cloudflared-config.yml`).

## Cómo desplegar un servicio

1. Clonar este repositorio en el servidor (o copiar solo la carpeta del servicio) dentro de `/opt/<servicio>`.
2. Si la carpeta incluye `.env.example`, copiarlo a `.env` y rellenar secretos, IPs y dominios.
3. Levantar el servicio:

   ```bash
   docker compose up -d
   ```

4. Seguir los pasos de primer arranque descritos en el `README.md` de cada servicio.

## Aviso sobre datos ofuscados

Las contraseñas, IPs, nombres de tailnet, dominio, nombre/UUID del tunnel e identificadores reales han sido sustituidos por marcadores (`${VARIABLES}`, `<LAN_IP>`, `<TAILSCALE_IP>`, `<EQUIPO>.<TAILNET>.ts.net`, `<DOMAIN>`, `<TUNNEL_NAME>`, `<UUID>`, ...). Nunca subas un `.env` real a este repositorio: está excluido en `.gitignore`.

## Registro de cambios

### 2026-12-09

- Actualizaciones aplicadas en producción:
  - Immich actualizado a `v3` (Postgres `15-vectorchord0.4.3-pgvectors0.2.0` + Valkey `9.2.0`).
  - Nextcloud actualizado a `35.0.3`.
  - Jellyfin fijado en `12.4`.
  - Vaultwarden actualizado a `1.37.5`.
  - Pi-hole actualizado a `2026.11.0`.
  - Joplin Server fijado en `3.7.6`.
- Sistema de backups cifrados automatizado con **Restic + Rclone** hacia Google Drive: volcados consistentes de Postgres (`pg_dumpall` en Immich y `pg_dump -Fc` en Joplin), modo mantenimiento de Nextcloud y copias consistentes con `sqlite3 .backup` para Vaultwarden, Pi-hole, Jellyfin y Actual Budget, con política de retención `14d / 8w / 12m` y notificaciones por Telegram.
- Cockpit deshabilitado (`cockpit.socket` inactivo).
- `/opt/portainer` eliminado del servidor; la carpeta `portainer/` de este repositorio queda únicamente como histórico.
- Syncthing consolidado como servicio `systemd --user` (incluyendo la sincronización de la bóveda de documentación en Obsidian).
- Nginx endurecido escuchando solo en loopback (`127.0.0.1:80` / `[::1]:80`) con CSP estricta, bloqueo de archivos ocultos, demo `/bikeme/` y proxy `/retro-games/` sin `sub_filter`.
- Especificaciones de hardware corregidas en este `README.md` (SSD NVMe 1 TB / `953,9 GiB` y Ubuntu `26.04.1 LTS`).

### 2026-11-01

- Revisión del estado del servidor frente a este repositorio. Hallazgos pendientes:
  - Syncthing corre en el host (no en Docker) y su configuración no coincide con el `docker-compose.yml` de `syncthing/`. Pendiente decidir su migración.
  - Cockpit (puerto de administración de systemd) sigue activo y no se usa. Pendiente deshabilitarlo.
  - Pendiente decidir la configuración de UFW y limitar a Tailscale los servicios que hoy escuchan en todas las interfaces.

### 2026-10-10

- Eliminado Portainer del servidor (contenedor e imagen). Ya no forma parte del homelab. Quedan por borrar `/data/portainer` y `/opt/portainer`, propiedad de root. La carpeta `portainer/` de este repositorio se conserva solo como histórico y no corresponde a ningún servicio en ejecución.
- Eliminado el script de copia de Vaultwarden (`bw-backup.sh`) porque tenía credenciales en claro. Las credenciales deben rotarse. Vaultwarden no tiene copia automática válida: ver [vaultwarden/README.md](vaultwarden/README.md).
- Pi-hole, Joplin, Nextcloud e Immich: las contraseñas pasan de `docker-compose.yml` a un `.env` con permisos 600. La configuración resultante se ha verificado como idéntica. Instalado el 2026-10-11 con `instalar.sh`: los `.env` (600) están en `/opt/<servicio>` y la configuración resultante es idéntica. No se reiniciaron contenedores.
- Corregida la descripción de acceso: el firewall UFW está desactivado, así que los servicios también son accesibles desde la LAN. Este estado es provisional hasta decidir la configuración de UFW (ver Pendiente).
- Eliminados AdGuard Home y el contenedor `astro-blog-1`. Quedan por borrar `/opt/adguard` y `/opt/Astro`, propiedad de root.
- Retirado el Tailscale Funnel, que daba 502.
- Pendiente:
  - Vaultwarden: actualizar de 1.36.0 a 1.37.4 (incluye parches de seguridad) y crear una copia válida.
  - Jellyfin: de 10.11 a 12.2.
  - Immich: de v2 a v3, revisando antes las notas de la versión.
  - Nextcloud: de 33 a 35, subiendo de una versión mayor en otra.
  - Pi-hole FTL: de 6.7 a 6.7.1.
  - Actualizar `blog-astro/README.md`: hoy el blog público es el portfolio (`/opt/proyectos/portfolio/dist`), no `/opt/Astro`.
  - Decidir si se activa UFW y si los servicios se limitan a la red de Tailscale.
