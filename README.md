# slowhc · SlowDNS con menú

Instala un servidor **SlowDNS** (compatible con dnstt: HTTP Custom y apps parecidas) con un solo comando, y trae un menú para activarlo, desactivarlo y desinstalarlo.

## Instalar

En el servidor, como root:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Messsiuuu/slowDNSHC/main/slowhc)
```

Te pregunta dos cosas:

- **Dominio NS del túnel**, por ejemplo `ns.tudominio.com`.
- **Puerto local** al que va el túnel: el de SSH, normalmente `22`.

Al final te muestra la **clave pública** (la que va en la app) y los **registros DNS** que tenés que crear.

Requisitos: Linux x86_64 con systemd (Ubuntu o Debian) y el puerto 53 UDP libre.

## Registros DNS

En tu dominio (si usás Cloudflare, con la nube **gris**, "solo DNS"):

| Tipo | Nombre               | Apunta a             |
|------|----------------------|----------------------|
| A    | `slow.tudominio.com` | la IP del servidor   |
| NS   | `ns.tudominio.com`   | `slow.tudominio.com` |

En la app van el dominio `ns.tudominio.com` y la clave pública.

## Tipos de registro DNS

El servidor acepta 14 tipos: **TXT**, **NULL**, **ST**, **FT**, **RX**, **VX**, **TU**, **HC**, **BX**, **LC**, **BO**, **KO**, **TA** y **RU**.

Por defecto los acepta todos: en HTTP Custom elegí **Automatic** para que encuentre uno que ande, o probá uno en particular.

Si querés que el servidor use uno solo, cambialo desde el menú (**Tipo de registro DNS**) o con `slowhc tipo NULL`. Ojo: los usuarios que usen otro tipo dejan de conectar hasta que lo cambien en la app. Para volver a aceptar todos: `slowhc tipo auto`.

## Menú

Escribí `slowhc` en el servidor:

```
SLOWHC · SlowDNS
  Estado:         ACTIVO   conexiones: 3
  Dominio (NS):   ns.tudominio.com
  Tipo:           automático (acepta los 14)

  1) Activar
  2) Desactivar
  3) Reiniciar
  4) Probar
  5) Tipo de registro DNS
  6) Actualizar
  7) Desinstalar
  0) Salir
```

Todo anda también sin menú: `slowhc activar`, `slowhc desactivar`, `slowhc probar`, `slowhc tipo NULL`, `slowhc --help`.

## Si ya tenías otro SlowDNS

El instalador lo detecta y te ofrece desactivarlo (no borra sus archivos). También te ofrece usar la misma clave y el mismo dominio, así no cambia nada en la app.

## Si no conecta

**Probar** consulta al servidor de dos formas: directo y por 1.1.1.1, como lo hace la app.

- **Directo falla:** el servicio no está andando, o el firewall del proveedor bloquea el puerto 53 UDP de entrada.
- **Directo anda y por 1.1.1.1 no:** revisá los registros A y NS. Si los acabás de crear, pueden tardar un rato en propagarse.
- **Anda unos minutos y después se corta solo:** algunos proveedores tienen un anti-DDoS que bloquea las respuestas DNS que salen del servidor. Pediles que excluyan tu IP.

## Seguridad

- El programa corre con un usuario propio sin privilegios (`slowhc`), encerrado por systemd: no puede escribir en el sistema ni ver `/root` ni `/home`.
- iptables lo limita a contestar desde el puerto 53 y a conectarse al puerto local del túnel. Cualquier otra conexión que intente hacia afuera se rechaza.
- Antes de instalar, se verifica la huella (sha256) del programa.

## Qué instala

- `/opt/slowhc/slowdns`: el programa.
- `/etc/slowhc/`: configuración y claves.
- `/usr/local/bin/slowhc`: el menú.
- El servicio `slowhc`.

Al desinstalar se borra todo eso. Si elegís guardar la clave, queda en `/root/slowhc-clave` y el instalador te la ofrece si volvés a instalar.
