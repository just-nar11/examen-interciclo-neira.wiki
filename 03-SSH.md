# 03 - Acceso Remoto SSH (puerto personalizado)

## 01 Arquitectura y Requisitos

- **Rol:** acceso remoto cifrado al servidor, en un puerto distinto al estándar.
- **Hostname:** `srv-neira` | **IP:** `192.168.1.146`
- **Puerto personalizado:** `2222/TCP` (se retira el 22)
- **Paquetes:** `openssh-server`, `policycoreutils-python-utils`
- **Configuración:** `/etc/ssh/sshd_config`
- **Cliente:** MobaXterm en Windows
- **Respaldos:** `/root/backups_interciclo/`

## 02 Despliegue y Configuración

### Respaldo previo
```bash
cp -p /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.$(date +%F_%H%M)
ls -l /root/backups_interciclo/
```
<img width="657" height="172" alt="Captura de pantalla 2026-11-22 125454" src="https://github.com/user-attachments/assets/9474f02f-ebce-45c5-8eb3-82746b921cfb" />

### Puerto 2222 junto al 22
Se mantuvo el 22 temporalmente para no perder acceso si algo fallaba.
```bash
echo "Port 22" >> /etc/ssh/sshd_config
echo "Port 2222" >> /etc/ssh/sshd_config
```

### Validación y reinicio
Antes de reiniciar se registró el puerto en SELinux y se abrió en el firewall.
```bash
sshd -t
systemctl restart sshd
ss -tlnp | grep sshd
```
<img width="653" height="187" alt="Captura de pantalla 2026-11-22 133203" src="https://github.com/user-attachments/assets/b7a62180-0a21-454c-9db1-f5e98e1be65a" />


### Cierre del puerto 22
Una vez comprobada la conexión por el 2222, se eliminó el 22.
```bash
sed -i '/^Port 22$/d' /etc/ssh/sshd_config
systemctl restart sshd
```

## 03 Aseguramiento SELinux/Firewall

### SELinux
Se autorizó el puerto con el tipo `ssh_port_t`, sin deshabilitar SELinux. Sin este paso, SELinux impide que `sshd` use el puerto.
```bash
semanage port -a -t ssh_port_t -p tcp 2222
semanage port -l | grep ssh
```

### Firewall
Solo se abre el puerto necesario y se cierran servicios que no se usan.
```bash
firewall-cmd --permanent --add-port=2222/tcp
firewall-cmd --permanent --remove-service=ssh
firewall-cmd --permanent --remove-service=cockpit
firewall-cmd --permanent --remove-service=dhcpv6-client
firewall-cmd --reload
firewall-cmd --list-all
```
<img width="791" height="599" alt="Captura de pantalla 2026-11-22 132541" src="https://github.com/user-attachments/assets/b0b83673-73ae-4705-81b3-0fb83bceed56" />

<img width="630" height="105" alt="Captura de pantalla 2026-11-22 132827" src="https://github.com/user-attachments/assets/61e58a99-b4af-4900-9cd1-446154f11086" />



## 04 Pruebas de Aceptación y Troubleshooting

### Conexión por dominio y puerto personalizado
Desde MobaXterm (Windows), usando el nombre resuelto por el DNS propio:
```
ssh nei-rj11@ssh.neira.lab -p 2222
```
<img width="661" height="542" alt="Captura de pantalla 2026-11-22 172351" src="https://github.com/user-attachments/assets/afe02fa2-95ba-47f9-9cef-4e9046c9d6ba" />

### Verificación en el servidor
`ss -tlnp | grep sshd` muestra a `sshd` escuchando únicamente en el puerto 2222.

### Incidente
(Agrega aquí un error real que hayas tenido con SSH. Si no tuviste ninguno, remite a los incidentes de `00-Entorno-Base` y `02-HTTPD`.)