# 02 - Servidor Web (Apache httpd)

## 01 Arquitectura y Requisitos

- **Rol:** servidor web que publica la página de prueba de CentOS personalizada (modalidad individual).
- **Hostname:** `srv-neira` | **IP:** `192.168.1.146`
- **Puerto:** 80/TCP
- **Paquetes:** `httpd` (con `centos-logos-httpd` como dependencia)
- **Configuración:** `/etc/httpd/conf/httpd.conf`
- **Contenido:** `/var/www/html/index.html` y `/var/www/html/logo.png`
- **Respaldos:** `/root/backups_interciclo/`

## 02 Despliegue y Configuración

### Respaldos previos
```bash
cp -p /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf.$(date +%F_%H%M)
cp -p /usr/share/httpd/noindex/index.html /root/backups_interciclo/index.html.original.$(date +%F_%H%M)
ls -l /root/backups_interciclo/
```
<img width="657" height="172" alt="Captura de pantalla 2026-11-22 125454" src="https://github.com/user-attachments/assets/e00fb4d7-4479-4848-a341-b8c5151b5bb8" />


### ServerName
```bash
echo "ServerName web.neira.lab" >> /etc/httpd/conf/httpd.conf
httpd -t
```

### Página personalizada
Se mantiene la página de prueba de CentOS. Solo se cambió el título por el nombre del estudiante y se añadió el logo institucional en la cabecera, junto al de CentOS.
```bash
sed -i 's|<title>.*</title>|<title>Justin Neira</title>|' /var/www/html/index.html
sed -i 's|<h1[^>]*>.*</h1>|<h1>JUSTIN NEIRA</h1>|' /var/www/html/index.html
```
El logo `logo.png` se subió por SFTP (MobaXterm) a `/home/nei-rj11/` y se copió con `cp` a `/var/www/html/`. Se insertó con `sed` dentro del `<nav>` de la cabecera, con la misma altura que el logo de CentOS (38 px).

### Arranque
```bash
systemctl enable --now httpd
```

## 03 Aseguramiento SELinux/Firewall

### Firewall
```bash
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
firewall-cmd --list-all
```

### SELinux
Los archivos web tienen el contexto `httpd_sys_content_t`, aplicado con `restorecon`, sin deshabilitar SELinux.
```bash
restorecon -Rv /var/www/html/
ls -lZ /var/www/html/
```
<img width="726" height="122" alt="Captura de pantalla 2026-11-22 132309" src="https://github.com/user-attachments/assets/a1853085-75d5-451c-ad26-2506f02e7f25" />

## 04 Pruebas de Aceptación y Troubleshooting

### Estado del servicio y firewall
`httpd` está `enabled` y `active (running)`, escuchando en el puerto 80, y `http` aparece en los servicios del firewall.

<img width="791" height="599" alt="Captura de pantalla 2026-11-22 132541" src="https://github.com/user-attachments/assets/08098e97-e00a-4494-855f-26602977bdb8" />


### Acceso desde el navegador por dominio
Se abrió `http://web.neira.lab` desde Windows. Se ve el título JUSTIN NEIRA y el logo de la universidad en la cabecera.

<img width="1351" height="671" alt="Captura de pantalla 2026-11-22 171043" src="https://github.com/user-attachments/assets/23e9fb82-0d9e-4cff-9dd6-bdba0acaab2f" />


### Incidente 1: `index.html` roto
- **Problema:** tras copiar la carpeta de la página de prueba, `grep` respondió `No existe el fichero o el directorio` para `/var/www/html/index.html`.
- **Causa:** `ls -l` mostró que `index.html` era un enlace simbólico (`lrwxrwxrwx`) hacia `../../testpage/index.html`, copiado tal cual y roto en esa ruta.
- **Solución:** se eliminó el enlace y se copió el archivo real desde `/usr/share/testpage/index.html`. Quedó como archivo regular (`-rw-r--r--`).

### Incidente 2: logo mal ubicado
- **Problema:** el logo quedó flotando sobre la página, se movía al redimensionar la ventana y se veía pequeño.
- **Causa:** se había usado `position:absolute`, y la edición manual con `nano` partió la línea larga del logo de CentOS (base64), que se mostró como imagen rota.
- **Solución:** se restauró la página original y se insertó el logo con `sed` dentro del `<nav>` de la cabecera. Se recortaron los bordes transparentes de la imagen y se fijó su altura en 38 px.