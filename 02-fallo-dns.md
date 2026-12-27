# Incidente 02: Fallo de resolución DNS en servidor Ubuntu

## Entorno y topología de red
* **Servidor:** Ubuntu Server en VirtualBox (NAT + Port Forwarding)
* **Servicio/archivo afectado:** Resolución de nombres (`/etc/resolv.conf`)

## Ticket / Síntoma
El servidor tiene conectividad hacia internet por dirección IP, pero no puede resolver nombres de dominio (`google.com` devuelve `Temporary failure in name resolution`) ni descargar paquetes o actualizaciones.

## Diagnóstico
1. **`ping -c 2 8.8.8.8`**: Responde con `0% packet loss`, confirmando que la tarjeta de red, la puerta de enlace y el enrutamiento hacia internet funcionan correctamente.
2. **`ping -c 2 google.com`**: Falla con `Temporary failure in name resolution`, lo que aísla el problema en la capa de resolución DNS.
3. **`cat /etc/resolv.conf`**: Se identificó que el archivo apuntaba a un servidor DNS inválido (`nameserver 192.0.2.1`).
4. **`nslookup google.com`**: Confirmó que la consulta DNS no obtenía respuesta.

## Evidencia (Diagnóstico)
![Diagnóstico de fallo DNS](screenshots/02-diagnostico-dns.png)

## Solución aplicada
Se restauró la configuración original de `/etc/resolv.conf` desde el respaldo para que el sistema volviera a gestionar los servidores DNS correctamente:
```bash
sudo mv /etc/resolv.conf.bak /etc/resolv.conf
```

## Validación
Se verificó nuevamente la resolución de nombres y el estado de los servidores DNS del sistema:
```bash
ping -c 2 google.com
resolvectl status | head -n 15
```
`ping -c 2 google.com` volvió a responder con `0% packet loss` y `resolvectl status` mostró los servidores DNS activos.

![Validación de resolución DNS](screenshots/02-validacion-dns.png)