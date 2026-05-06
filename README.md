# 🧪 Linux Lab – Infraestructura y Networking

## 🎯 Objetivo
Aprender administración de servidores Linux, redes y acceso remoto.

---

## 🖥️ Entorno
- Servidor: Ubuntu Server
- Red: 192.168.60.0/24
- Acceso: SSH desde Windows

---

## ⚙️ Instalación
Se instaló Ubuntu Server desde USB usando Rufus.

Configuraciones:
- Disco completo (LVM)
- Usuario: amarilla
- OpenSSH habilitado

---

## 🌐 Configuración de red

### Problema
El servidor no tenía IPv4, solo IPv6.

### Diagnóstico
```bash
ip a
ip route

```
### Solucion Temporal
``` bash
sudo dhclient enp2s0
```
### Configuracion IP Fija
archivo:
``` bash
/etc/netplan/00-installer-config.yaml
 ```
Configuracion
``` bash
network:
  version: 2
  ethernets:
    enp2s0:
      dhcp4: no
      addresses:
        - 192.168.60.158/24
      gateway4: 192.168.60.50
      nameservers:
        addresses: [192.168.60.50, 8.8.8.8]
```
Aplicacion
``` bash
sudo netplan apply
```
### Acceso SSH
Desde Windows:
``` bash
ssh user@192.168.x.x
```
### Aprendizaje
DHCP vs Ip fija
Configuracion de red con netplan
Uso de SSH
Diagnostico de red

### Proximos pasos 
* SSH sin contraseña
* Servidor web (NGINX)
* Escaneo con Nmap
```
Primer laboratorio: Instalacion y configuracion de red
06/05/2026
```
### Fin 






