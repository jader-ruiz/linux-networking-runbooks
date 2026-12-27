# Incidente 01: Servicio web (Nginx) inaccesible por bloqueo en firewall

## Entorno y topología de red
* **Host:** Windows (equipo principal)
* **Servidor invitado:** Ubuntu Server en VirtualBox
* **Red:** Modo **NAT** con reenvío de puertos (*Port Forwarding*):
  * `SSH`: TCP `127.0.0.1:2222` → invitado `:22`
  * `HTTP`: TCP `:8080` → invitado `:80`
* **Servicio afectado:** Nginx (puerto `80/tcp`)

## Ticket / Síntoma
Usuarios reportan que el sitio web alojado en el servidor Ubuntu no responde al intentar acceder desde el host (`curl -I http://localhost:8080` devuelve error de conexión).

## Diagnóstico
1. **`sudo systemctl status nginx --no-pager`**: El servicio se encontraba en estado `active (running)`.
2. **`sudo ss -tulpn | grep :80`**: Confirmado escuchando en el puerto `80`.
3. **`curl -I http://localhost`**: Responde `HTTP/1.1 200 OK` dentro del servidor (descarta fallo de la aplicación Nginx).
4. **`sudo ufw status verbose`**: Se identificó la regla `80/tcp DENY` bloqueando el tráfico entrante en el firewall local.
5. **Revisión de red en VirtualBox:** Como la VM está en modo NAT, se configuró la regla de reenvío de puertos con nombre único (`HTTP`) para exponer el puerto `80` de la VM en el puerto `8080` del host.

## Evidencia (Diagnóstico)
![Diagnóstico del bloqueo en UFW](screenshots/Screenshot%202026-12-26%20203325.png)

## Solución aplicada
1. Se verificó el orden de las reglas en `ufw` para asegurarse de que ninguna regla `DENY` quedara por encima:
   ```bash
   sudo ufw status numbered
   ```
2. Se eliminó la regla de bloqueo (`DENY`) sobre el puerto `80/tcp` (reemplazando `N` por el número correspondiente):
   ```bash
   sudo ufw delete N
   ```
3. Se permitió explícitamente el tráfico entrante en HTTP y se recargó el firewall:
   ```bash
   sudo ufw allow 80/tcp
   sudo ufw reload
   ```

## Validación
Desde la terminal del equipo host (Windows), se ejecutó la prueba apuntando al puerto reenviado:
```cmd
curl -I http://localhost:8080
```
Respuesta obtenida: `HTTP/1.1 200 OK`.

![Validación exitosa desde host](screenshots/Screenshot%202026-12-26%20204442.png)