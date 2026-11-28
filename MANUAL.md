# Manual de despliegue · Portainer y portal de proyectos

> **Dominios actualizados (noviembre de 2026).** Este despliegue se hizo con los dominios de la práctica, que son los que aparecen en los ficheros y en el manual. Ahora está publicado en el dominio de mi empresa, **ereborsystems.com** (Erebor Systems):
>
> - `tungtungsaur.es` (portal) → https://ereborsystems.com y https://www.ereborsystems.com
> - `portainer.tungtungsaur.es` → no cambia


**Índice:** [1. La idea](#1-la-idea) · [2. Portainer](#2-portainer) · [3. El portal de proyectos](#3-el-portal-de-proyectos) · [4. Añadir un proyecto nuevo](#4-añadir-un-proyecto-nuevo) · [5. Reiniciar sin tirar los demás](#5-reiniciar-sin-tirar-los-demás) · [6. ⚠️ Avisos](#6-️-avisos-errores-que-me-encontré)

---

## 1. La idea

Cada proyecto del dominio `tungtungsaur.es` va en su **propio subdominio** (`lamp.`, `portainer.`...) y en su **propio stack** (`~/stacks/<nombre>`). Así se pueden añadir proyectos nuevos sin tocar los que ya hay. En la raíz del dominio, el portal los reúne todos.

El camino de una visita es siempre el mismo:

```
Navegador ─HTTPS─> Nginx Proxy Manager ─red "proxy"─> contenedor del proyecto
```

Para cada proyecto nuevo hacen falta tres cosas: **un registro DNS**, **un stack** y **un proxy host en NPM**.

## 2. Portainer

### 2.1. El `docker-compose.yml`

| Línea | Qué hace |
|---|---|
| `image: portainer/portainer-ce:lts` | Edición gratuita (Community Edition), rama de soporte largo. |
| `container_name: portainer` | Nombre fijo: NPM lo encuentra como `portainer` en la red `proxy`. |
| `command: --http-enabled` | Activa la interfaz HTTP en el 9000. Por defecto solo usa HTTPS en el 9443 con un certificado propio; como el HTTPS lo pone NPM, dentro de Docker basta con HTTP. |
| `/var/run/docker.sock` | El "enchufe" del Docker del servidor. Con él, Portainer ve y controla **todos** los contenedores: por eso tiene tanto poder como root y necesita una contraseña fuerte. |
| `portainer-data:/data` | Volumen con los usuarios y la configuración de Portainer. |
| `networks: proxy` | La red compartida con NPM. Sin `ports:`: solo se entra a través del proxy. |

### 2.2. Despliegue

1. **DNS:** registro **A** `portainer` hacia la IP del VPS. Comprobarlo con el DNS del propio proveedor, que es el primero en tenerlo: `nslookup portainer.tungtungsaur.es dns1.nominalia.com`.
2. **Stack:**
   ```bash
   mkdir -p ~/stacks/portainer && cd ~/stacks/portainer   # copiar aquí docker-compose.yml
   docker compose up -d && docker compose ps
   ```
3. **NPM → Add Proxy Host:**
   - `portainer.tungtungsaur.es` → `http://portainer:9000`.
   - Activar **Websockets Support** (la consola de los contenedores lo necesita) y Block Common Exploits.
   - SSL: certificado nuevo de Let's Encrypt, Force SSL y HTTP/2.
4. **Primer acceso (menos de 5 minutos después de arrancar):** crear el usuario `admin` con una contraseña de 12 caracteres o más. El formulario pide un **Setup token**, que se saca del registro del contenedor:
   ```bash
   docker logs portainer 2>&1 | grep setup_token= | tail -1
   ```
5. **Get Started** → entorno `local`: ya se ven todos los contenedores, imágenes, redes, volúmenes y stacks del servidor.

## 3. El portal de proyectos

`portal_tung` es un `nginx:alpine` que sirve la carpeta `html/` en solo lectura. La página no tiene servidor propio: todo lo hace el navegador.

- **`proyectos.json`:** la lista de proyectos. Por cada uno: nombre, subdominio, `url` (adonde lleva la tarjeta), `salud` (qué dirección se consulta para saber si está en línea), descripción, etiquetas y estado.
- **`index.html`:**
  - **Barra de subdominios:** escribe uno a uno los subdominios del JSON.
  - **Mapa en directo:** un `canvas` con forma de sistema solar. El proxy es el sol y cada proyecto, un planeta en su órbita. Se pausa si la pestaña no se ve y respeta la opción del sistema de reducir animaciones.
  - **Tarjetas:** cada 20 segundos se consulta la dirección `salud` de cada proyecto, con su latencia en ms y un historial de 24 barras.
  - **Privacidad:** la página no muestra IP, puertos ni nombres internos: solo la arquitectura.

```bash
mkdir -p ~/stacks/portal_tung && cd ~/stacks/portal_tung   # copiar docker-compose.yml y html/
chmod -R a+rX html                                          # ver la sección de avisos
docker compose up -d
```

NPM: proxy host `tungtungsaur.es` y `www.tungtungsaur.es` → `http://portal_tung:80`, con certificado. Ahora el mismo destino se publica como `ereborsystems.com` y `www.ereborsystems.com`.

## 4. Añadir un proyecto nuevo

1. Registro DNS `A` del subdominio.
2. Su stack en `~/stacks/<nombre>`, conectado a la red `proxy` y sin `ports:`.
3. Su proxy host en NPM con certificado.
4. Una entrada nueva en `html/proyectos.json` (copiar una existente y cambiar los datos). Lo mejor es que el campo `salud` sea una dirección ligera que no cuente como visita, por ejemplo `/health.php` en el LAMP o `/api/system/status` en Portainer. No hace falta reiniciar nada: el portal lee el JSON cada vez que se carga.

## 5. Reiniciar sin tirar los demás

| Comando | Qué afecta |
|---|---|
| `docker compose restart portainer` (en `~/stacks/portainer`) | Solo Portainer |
| `docker restart portal_tung` | Solo el portal |
| `docker compose up -d` | Recrea solo lo que haya cambiado en ese stack |
| `docker compose pull && docker compose up -d` | Actualiza la imagen de ese stack |
| `docker exec npm nginx -s reload` | Recarga NPM sin cortar ninguna web |
| `systemctl restart docker` / `reboot` | Todo el servidor: solo como último recurso |

## 6. ⚠️ Avisos: errores que me encontré

Esta sección reúne, aparte del manual, los errores que me encontré durante el despliegue. Cada aviso dice qué se ve, por qué pasa y cómo se soluciona, para reconocerlo rápido si vuelve a salir.

> [!WARNING]
> **`403 Forbidden` (firma `nginx/…`) en el portal**
>
> **Por qué pasa:** `scp` desde Windows creó la carpeta `html` con permisos `700`, y el usuario `nginx` del contenedor no podía leerla (`Permission denied` en `docker logs`)
>
> **Solución:** `chmod -R a+rX html` (la `X` mayúscula solo da permiso de entrada a las carpetas)

> [!WARNING]
> ***Internal Error* al pedir el certificado de Portainer**
>
> **Por qué pasa:** El registro DNS `portainer` aún no existía (`Non-existent domain`)
>
> **Solución:** Crear el registro A, esperar a que resuelva y repetir la petición

> [!WARNING]
> **`ERR_SSL_UNRECOGNIZED_NAME_ALERT`**
>
> **Por qué pasa:** El DNS ya funcionaba, pero NPM aún no tenía certificado para ese nombre
>
> **Solución:** Volver a pedir el certificado en la pestaña SSL

> [!WARNING]
> **Portainer muestra *timed out for security purposes***
>
> **Por qué pasa:** Pasaron más de 5 minutos sin crear el administrador
>
> **Solución:** `docker restart portainer` y crearlo enseguida, con el token nuevo

> [!WARNING]
> **El LAMP sumaba visitas solo**
>
> **Por qué pasa:** El portal comprobaba la página principal, y cada carga cuenta como visita
>
> **Solución:** Campo `salud` → `health.php`

---

Autor: **Alejandro Padilla Acedo** · 2º ASIR · IES Politécnico Jesús Marín · 2026/2027
