# Syncthing

> Sincronización continua de archivos P2P, sin servidor central en la nube. [Docs](https://syncthing.net) · Licencia: MPL-2.0 (código abierto).

## Qué es

Syncthing sincroniza carpetas entre dispositivos cifrando el tráfico (TLS) y hablando directamente entre ellos (LAN o a través de Tailscale): no hay servidores intermedios que guarden tus datos. Detecta cambios en tiempo real y resuelve conflictos conservando ambas versiones.

## Qué sustituye

- **Dropbox / Sync.com / Google Drive** como mecanismo de sincronización de carpetas entre PC, servidor y móvil.

## Para qué lo uso

En el servidor corre de forma consolidada como **servicio systemd de usuario** (`syncthing.service`, `syncthing serve --no-browser`), no como contenedor. La carpeta clave es `/data/sincronizar`, que se replica entre el servidor, mi PC y el móvil:

- `/data/sincronizar/musicas` → la consume Jellyfin (montada en `/musicas`).
- `/data/sincronizar/mundial` → biblioteca de vídeo de Jellyfin (`/mundial`).
- `/data/sincronizar/obsidian-homelab` → bóveda de documentación técnica del homelab sincronizada entre equipos.

Es decir: meto música o vídeos en el PC y al momento están en el servidor, listos para hacer streaming desde cualquier sitio vía Tailscale.

## Instalación

1. En el servidor (y en cada equipo a sincronizar):

   ```bash
   sudo apt install syncthing
   systemctl --user enable --now syncthing
   ```

   La unidad de usuario ejecuta `syncthing serve --no-browser`; el binario oficial también puede instalarse desde el repo de syncthing.

2. Abrir la UI en `http://<LAN_IP>:8384` (o `http://<TAILSCALE_IP>:8384`, según la dirección configurada en `config.xml`). Si la vinculas solo a loopback (`127.0.0.1:8384`), accede mediante port-forwarding por SSH o `tailscale serve`.

3. Añadir el ID de dispositivo de cada equipo (PC, móvil) y aceptar el enlace en ambos lados.

4. Crear la carpeta a compartir (`/data/sincronizar`), asignarla a los dispositivos y elegir el modo de sincronización (sugerido: "Enviar y recibir" en el servidor).

5. En el móvil (app **Syncthing-Fork** para Android) enlazar con el ID del servidor y montar la misma carpeta.

## Acceso

| Qué | Dónde |
|---|---|
| UI web | `http://<LAN_IP>:8384` / `http://<TAILSCALE_IP>:8384` |
| Sincronización P2P | `22000` (TCP/QUIC) |
| Datos | `/data/sincronizar` |

## Backups

El propio Syncthing aporta redundancia entre dispositivos (los datos existen en 2-3 equipos). Además, `/data/sincronizar` y `~/.local/state/syncthing` se respaldan diariamente mediante **Restic** cifrado hacia Google Drive (ver [server-backup/](../server-backup/)).
