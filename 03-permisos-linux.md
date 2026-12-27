# Incidente 03: Error de permisos en aplicación/script (`Permission denied`)

## Entorno y topología
* **Servidor:** Ubuntu Server en VirtualBox (usuario `vboxuser`)
* **Archivos afectados:** `~/app-demo/iniciar.sh` y `~/app-demo/config.env`

## Ticket / Síntoma
El script `iniciar.sh` no permite ejecutarse y, al lanzarlo con `bash`, falla al intentar leer el archivo de configuración `config.env` devolviendo `Permission denied`.

## Diagnóstico
1. **`whoami`**: Confirmó que el usuario de ejecución es `vboxuser`.
2. **`~/app-demo/iniciar.sh`**: Falló con `Permission denied` porque el script no contaba con permiso de ejecución (`x`).
3. **`bash ~/app-demo/iniciar.sh`**: Falló con `cat: /home/vboxuser/app-demo/config.env: Permission denied` al no poder leer la configuración.
4. **`ls -la ~/app-demo`**: Identificó dos causas raíz:
   * `config.env` pertenecía a `root:root` con permisos `600` (`-rw-------`).
   * `iniciar.sh` tenía permisos `664` (`-rw-rw-r--`), sin bit de ejecución.

## Evidencia (Diagnóstico)
![Diagnóstico de errores de permisos](screenshots/03-diagnostico-permisos.png)

## Solución aplicada (principio de mínimo privilegio)
En lugar de aplicar `chmod 777` (mala práctica de seguridad), se asignó el propietario y los permisos estrictamente necesarios:
```bash
sudo chown $USER:$USER ~/app-demo/config.env
sudo chmod 640 ~/app-demo/config.env
chmod 750 ~/app-demo/iniciar.sh
```
* **`640` en `config.env` (`-rw-r-----`):** lectura/escritura solo para el dueño, lectura para el grupo y sin acceso para otros usuarios.
* **`750` en `iniciar.sh` (`-rwxr-x---`):** ejecución permitida para el dueño y el grupo, sin acceso para otros usuarios.

## Validación
Se comprobaron los nuevos permisos y se ejecutó el script directamente:
```bash
ls -la ~/app-demo
~/app-demo/iniciar.sh
```
El script se ejecutó sin errores e imprimió correctamente `DB_HOST=127.0.0.1`.

![Validación de permisos corregidos](screenshots/03-validacion-permisos.png)