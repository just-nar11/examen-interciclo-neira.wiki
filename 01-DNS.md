# 01 - Servidor DNS (BIND)

## 01 Arquitectura y Requisitos

- **Rol:** servidor DNS autoritativo de la zona `neira.lab`, con reenvío a `8.8.8.8` para nombres externos.
- **Hostname:** `srv-neira` | **IP:** `192.168.1.146`
- **Puerto:** 53 TCP/UDP
- **Paquetes:** `bind`, `bind-utils`
- **Configuración:** `/etc/named.conf`
- **Zona:** `/var/named/neira.lab.zone`
- **Respaldos:** `/root/backups_interciclo/`

## 02 Despliegue y Configuración

### Respaldo previo
```bash
cp -p /etc/named.conf /root/backups_interciclo/named.conf.$(date +%F_%H%M)
ls -l /root/backups_interciclo/
```
<img width="721" height="105" alt="Captura de pantalla 2026-11-22 123220" src="https://github.com/user-attachments/assets/a9ecb348-412f-4e6d-8a0b-e410d32650ea" />


### Cambios en named.conf
Escucha en la IP del servidor, acepta consultas externas, reenvía a 8.8.8.8 y declara la zona.
```bash
grep -nE "listen-on|allow-query|forwarders|neira" /etc/named.conf
```
<img width="673" height="145" alt="Captura de pantalla 2026-11-22 123850" src="https://github.com/user-attachments/assets/c9adeea4-c1d8-4edc-90a9-63c0b73fd085" />


### Archivo de zona `/var/named/neira.lab.zone`
```
$TTL 86400
@   IN  SOA ns1.neira.lab. admin.neira.lab. (
        2026112201 ; serial
        3600       ; refresh
        1800       ; retry
        604800     ; expire
        86400 )    ; minimum
@       IN  NS  ns1.neira.lab.
ns1     IN  A   192.168.1.146
web     IN  A   192.168.1.146
ssh     IN  A   192.168.1.146
admin   IN  A   192.168.1.146
```

### Validación y arranque
```bash
named-checkconf
named-checkzone neira.lab /var/named/neira.lab.zone
systemctl enable --now named
systemctl status named
```
La validación respondió `OK` y el servicio quedó `active (running)`.

<img width="682" height="468" alt="Captura de pantalla 2026-11-22 124219" src="https://github.com/user-attachments/assets/b4950e5a-0f24-4cbe-9f17-0ac42df32339" />


## 03 Aseguramiento SELinux/Firewall

### Firewall
Solo se habilita el servicio DNS.
```bash
firewall-cmd --permanent --add-service=dns
firewall-cmd --reload
firewall-cmd --list-all
```
<img width="541" height="275" alt="Captura de pantalla 2026-11-22 124328" src="https://github.com/user-attachments/assets/40ff682e-efe0-42ca-b4f0-85a8b0439222" />


### SELinux
El archivo de zona se dejó con propietario `root:named`, permisos `640` y el contexto correcto, sin deshabilitar SELinux.
```bash
chown root:named /var/named/neira.lab.zone
chmod 640 /var/named/neira.lab.zone
restorecon -v /var/named/neira.lab.zone
getenforce
ls -lZ /var/named/neira.lab.zone
```
Resultado: `Enforcing` y contexto `named_zone_t`.

<img width="802" height="116" alt="Captura de pantalla 2026-11-22 124420" src="https://github.com/user-attachments/assets/ec9911ad-922c-4554-8611-269842da6a3c" />


## 04 Pruebas de Aceptación y Troubleshooting

### Desde el servidor
```bash
dig @127.0.0.1 web.neira.lab
dig @192.168.1.146 ssh.neira.lab
```
Ambos nombres responden `192.168.1.146` con `status: NOERROR` y la bandera `aa` (respuesta autoritativa).

<img width="658" height="604" alt="Captura de pantalla 2026-11-22 124833" src="https://github.com/user-attachments/assets/8b1a6f94-7d1c-4c84-ab18-d2ba4861a895" />


### Desde el cliente (Windows)
Se configuró el DNS del adaptador Wi-Fi con `192.168.1.146`.
```
nslookup web.neira.lab 192.168.1.146
nslookup ssh.neira.lab
```
