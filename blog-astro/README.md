# Portfolio con Astro + nginx + Cloudflare Tunnel

> [Astro](https://astro.build) es un generador de sitios estáticos ultrarrápido (licencia MIT, código abierto); la entrega la sirve el **nginx del host** escuchando en loopback (`127.0.0.1:80` y `[::1]:80`) y se expone a Internet con un **Cloudflare Tunnel**, sin abrir puertos en el router.

## Qué es

Mantengo el portfolio personal en Astro 7 + Tailwind CSS v4, lo compilo con `astro build` y el resultado (`<RUTA_DIST>`) se sirve como archivos estáticos desde el nginx del servidor. Sin base de datos, sin PHP, sin superficie de ataque más allá de ficheros estáticos y cabeceras de seguridad/CSP estrictas.

El tráfico exterior no llega nunca al router ni a un puerto público: un `cloudflared` saliente conecta el servidor con la red de Cloudflare, que resuelve `<DOMAIN>` y termina el TLS en su edge.

```
 [Internet] ──> Cloudflare edge (DNS + TLS de <DOMAIN>)
                    │  túnel saliente <TUNNEL_NAME>
                    ▼
 [Servidor] cloudflared ──> http://localhost:80 ──> nginx (loopback) ──> <RUTA_DIST> (Astro) + /bikeme/ + /retro-games/
```

## Qué sustituye

- **Hosting WordPress de pago** (SiteGround, GoDaddy...) y plataformas tipo Medium o Blogger, que monetizan con tus datos o contenido publicitario.
- El **port-forwarding del router** y la gestión de certificados Let's Encrypt con certbot: el tunnel es saliente y Cloudflare sirve HTTPS con certificado propio para `<DOMAIN>`.

## Para qué lo uso

Como portfolio personal público desde el homelab: `https://<DOMAIN>` (con redirección `301` desde `www.<DOMAIN>`). El nginx del host escucha únicamente en `127.0.0.1:80` y `[::1]:80`, sirve también la demo estática `/bikeme/`, bloquea archivos ocultos (`/.git`, `/.env`, etc.), aplica cabeceras de seguridad + CSP estricta y hace proxy de `/retro-games/` hacia el servicio local en `127.0.0.1:3000` con rutas relativas (sin `sub_filter`) (ver [nginx-site.conf](nginx-site.conf)).

## Instalación

1. Generar el sitio:

   ```bash
   npm create astro@latest blog    # o clonar tu repo del blog
   cd blog
   npm install && npm run build    # deja el sitio estático en ./dist
   ```

2. Configurar nginx en el host. Copiar [nginx-site.conf](nginx-site.conf) (sustituyendo `<DOMAIN>` y la ruta del `dist/`):

   ```bash
   sudo cp nginx-site.conf /etc/nginx/sites-available/<DOMAIN>
   sudo ln -sfn /etc/nginx/sites-available/<DOMAIN> /etc/nginx/sites-enabled/<DOMAIN>
   sudo nginx -t && sudo systemctl reload nginx
   ```

3. Crear el tunnel y apuntar el DNS de Cloudflare (dominio ya registrado en la cuenta):

   ```bash
   cloudflared tunnel login
   cloudflared tunnel create <TUNNEL_NAME>
   cloudflared tunnel route dns <TUNNEL_NAME> <DOMAIN>
   cloudflared tunnel route dns <TUNNEL_NAME> www.<DOMAIN>
   ```

4. Colocar [cloudflared-config.yml](cloudflared-config.yml) en `/etc/cloudflared/config.yml` con el UUID real del tunnel en `credentials-file` e instalar el servicio:

   ```bash
   sudo cloudflared service install
   sudo systemctl enable --now cloudflared
   ```

5. Comprobar: `curl -I https://<DOMAIN>` (respuesta `server: cloudflare`) y localmente en el servidor `curl -I -H "Host: <DOMAIN>" http://127.0.0.1:80`.

6. Para publicar cambios: `npm run build` y listo — nginx sirve los cambios de `<RUTA_DIST>` al instante, sin reiniciar nada.

## Acceso

| Qué | Dónde |
|---|---|
| Portfolio (público) | `https://<DOMAIN>` (y `301` desde `https://www.<DOMAIN>`) vía Cloudflare Tunnel |
| Demo BikeMe | `https://<DOMAIN>/bikeme/` (estático dentro de `<RUTA_DIST>`) |
| Retro-games | `https://<DOMAIN>/retro-games/` → proxy a `127.0.0.1:3000` |

## Alternativa con Docker

Si se prefiere no tocar el nginx del host, [docker-compose.yml](docker-compose.yml) levanta el `dist/` en un contenedor `nginx:alpine` en el puerto **4321** (`docker compose up -d`). En ese caso basta con cambiar el `service:` del ingress del tunnel a `http://localhost:4321`.

> **2026-10-10 / 2026-12-09:** el contenedor `astro-blog-1` fue eliminado del servidor. El sitio público actual es el portfolio estático en Astro 7 servido por nginx en loopback desde `<RUTA_DIST>`, con CSP estricta, bloqueo de dotfiles y sin `sub_filter` en `/retro-games/`.

## Backups

El código fuente del portfolio y la configuración de `/etc/nginx` y `/etc/cloudflared` se incluyen en el backup diario cifrado con **Restic** hacia Google Drive; `dist/` es reproducible con `npm run build`. Del tunnel solo se conserva el fichero de credenciales (`/etc/cloudflared/<UUID>.json`): si se pierde, se regenera con `cloudflared tunnel create`.
