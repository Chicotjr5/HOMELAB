# Tailscale

> VPN mesh moderna sobre WireGuard: crea una red privada entre todos tus dispositivos estén donde estén. [Docs](https://tailscale.com) · Cliente de código abierto (BSD-3), plan gratuito hasta 3 usuarios / 100 dispositivos.

## Qué es

Tailscale instala una interfaz de red virtual (`tailscale0`) en cada dispositivo con una IP estable `100.x.y.z` y un nombre DNS (`<EQUIPO>.<TAILNET>.ts.net`) y conecta los extremos con WireGuard, atravesando NAT automáticamente. No hay que abrir puertos en el router ni mantener un servidor VPN clásico (OpenVPN/IPSec).

En este homelab es la **capa de acceso a todos los demás servicios**: sin estar en la tailnet, los servicios simplemente no son alcanzables desde Internet.

## Qué sustituye

- **Port-forwarding manual en el router** (y sus riesgos de seguridad).
- **OpenVPN / WireGuard "a mano" / IPSec**: configuración de claves, servidores relay, etc.
- **ZeroTier / Angelator / soluciones tipo "cloudflare tunnel"** de planes limitados o cerrados.
- La exposición pública de servicios con IP dinámica de mi casa.

## Mi topología

| Dispositivo | Rol | Sistema |
|---|---|---|
| Servidor (`<EQUIPO>`, `<TAILSCALE_IP>`) | Aloja todos los contenedores del homelab | Linux (Ubuntu) |
| PC de sobremesa (`<EQUIPO2>`) | Uso diario, cliente de Syncthing/Jellyfin/Nextcloud | Linux/Windows |
| Móvil (`<MOVIL>`) | Consumidor de los servicios en movilidad | Android |

(El nombre de la tailnet y los IDs de equipo reales van ofuscados; sustitúyelos por los tuyos.)

## Instalación

1. En el servidor y cada dispositivo:

   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   sudo tailscale up
   ```

2. Autorizar los dispositivos en <https://login.tailscale.com>. Activar **MagicDNS** para resolver `<EQUIPO>.<TAILNET>.ts.net`.

3. Comprobar la malla:

   ```bash
   tailscale status
   ```

4. Acceder a cualquier servicio por su IP tailscale: p. ej. `http://<TAILSCALE_IP>:8096` (Jellyfin) o `http://<TAILSCALE_IP>:2283` (Immich).

## HTTPS y publicación (lo que uso)

**Certificados TLS por equipo** (`tailscale cert`) — los usa Vaultwarden para escuchar en `https://<EQUIPO>.<TAILNET>.ts.net:8443`:

```bash
sudo tailscale cert <EQUIPO>.<TAILNET>.ts.net
```

**`tailscale serve`** — permite publicar un servicio ligado a loopback con HTTPS interno dentro de la tailnet cuando se necesita (actualmente no hay reglas activas tras retirar los servicios que lo utilizaban):

```bash
tailscale serve --bg --https=443 http://127.0.0.1:<PUERTO_LOCAL>
tailscale serve status
```

**`tailscale funnel` (retirado)** — anteriormente se utilizó de forma puntual, pero está retirado; la única exposición pública actual a Internet pasa por **Cloudflare Tunnel** → nginx en loopback (`https://<DOMAIN>`).

> `serve` queda solo dentro de la tailnet; no se expone ningún servicio privado mediante `funnel`.

## Seguridad aplicada

- Ningún puerto abierto en el router: la entrada privada a casa es la tailnet (y la exposición web pública usa exclusivamente Cloudflare Tunnel).
- Los servicios privados son accesibles en LAN + Tailscale (o exclusivamente en `<TAILSCALE_IP>`, como BikeMe).
- Certificados `*.ts.net` en lugar de Let's Encrypt para servicios privados HTTPS dentro de la tailnet.

## Gestión

```bash
tailscale status          # estado de la malla
tailscale netcheck        # diagnóstico NAT
sudo tailscale down       # desconectar el equipo
tailscale serve status    # qué está publicado
```
