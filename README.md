# Linux & Networking Troubleshooting Runbooks

Colección de *runbooks* técnicos documentando el diagnóstico, la resolución y la validación de incidentes reales simulados en **Ubuntu Server** (VirtualBox).

## Índice de Incidentes

* [Incidente 01: Servicio web (Nginx) inaccesible por bloqueo en firewall (`ufw`)](01-firewall-nginx.md)
* [Incidente 02: Fallo de resolución DNS (`/etc/resolv.conf`)](02-fallo-dns.md)
* [Incidente 03: Error de permisos en aplicación/script (`Permission denied`)](03-permisos-linux.md)
* *Incidente 04: Saturación de disco y procesos (próximamente)*

## Tecnologías y herramientas
* Ubuntu Server (VirtualBox, NAT + Port Forwarding)
* `ufw`, `systemctl`, `ss`, `curl`, `ssh`, `ping`, `nslookup`, `resolvectl`
* Nginx