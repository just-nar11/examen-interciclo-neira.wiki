# 00 - Entorno Base

## 01 Arquitectura y Requisitos

- **Rol:** nodo base sobre el que se despliegan DNS, HTTPD y SSH.
- **Sistema operativo:** CentOS Stream 10 (Coughlan), kernel 6.12.0-269.el10.x86_64.
- **Virtualización:** VirtualBox, red en modo puente (adaptador `enp0s3`).
- **Usuario:** `nei-rj11` | **Hostname:** `srv-neira`
- **IP:** `192.168.1.146/24` | **Gateway:** `192.168.1.1`
- **Paquetes:** `bind`, `bind-utils`, `httpd`, `openssh-server`, `firewalld`, `policycoreutils-python-utils`, `nano`
- **Respaldos:** `/root/backups_interciclo/`

## 02 Despliegue y Configuración

### Hostname
```bash
su -
hostnamectl set-hostname srv-neira
exec bash
hostnamectl
whoami
```
<img width="612" height="405" alt="Captura de pantalla 2026-11-22 120228" src="https://github.com/user-attachments/assets/af4ddd91-b8fe-4f8d-9b15-fcda680d43d1" />


### Direccionamiento
La IP fue asignada inicialmente por DHCP y se fijó como estática, porque el DNS no puede cambiar de dirección.
```bash
ip a
ip route | grep default
nmcli con mod "enp0s3" ipv4.method manual ipv4.addresses 192.168.1.146/24 ipv4.gateway 192.168.1.1 ipv4.dns 8.8.8.8
nmcli con up "enp0s3"
```

<img width="619" height="502" alt="Captura de pantalla 2026-11-22 115810" src="https://github.com/user-attachments/assets/e454cb97-4b3c-4731-8462-a3d86fbb593f" />

### Paquetes y carpeta de respaldos
```bash
mkdir -p /root/backups_interciclo
dnf install -y bind bind-utils httpd openssh-server firewalld policycoreutils-python-utils nano
systemctl enable --now firewalld
```

## 03 Aseguramiento SELinux/Firewall

- `firewalld` activo y habilitado en el arranque.
- SELinux permanece en modo **Enforcing** durante toda la práctica; no se deshabilitó.
- Las reglas de cada servicio se documentan en las páginas `01-DNS`, `02-HTTPD` y `03-SSH`.

```bash
systemctl is-active firewalld
getenforce
```

## 04 Pruebas de Aceptación y Troubleshooting

### Conectividad a Internet (10 paquetes)
```bash
ping -c 10 8.8.8.8
```
Resultado: 10 paquetes enviados, 10 recibidos, 0 % de pérdida.

<img width="823" height="397" alt="Captura de pantalla 2026-11-22 122154" src="https://github.com/user-attachments/assets/7a3e6522-a60e-4f0e-a35e-658caee1dfa7" />


### Verificación final de respaldos y servicios
```bash
ls -l /root/backups_interciclo/
systemctl is-active named httpd sshd
```
<img width="832" height="533" alt="Captura de pantalla 2026-11-22 123027" src="https://github.com/user-attachments/assets/2aac2185-2718-4cd1-81ff-d9227c976f5a" />

