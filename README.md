### Pulse Monitoring Proxmox con Docker Compose | Monitoriza tus servidores PROXMOX con Pulse en Docker

Este proyecto despliega [Pulse](https://github.com/rcourtman/pulse), una herramienta de monitorización ligera para clústeres Proxmox VE.
Con Pulse podrás visualizar de manera centralizada el estado de tus nodos y máquinas virtuales.
https://blogger.googleusercontent.com/img/a/AVvXsEh_BKBsziT01NveeegjcPKevw9YzcCFbMMkt3KI2FxC00knhn88ytBXC1Oomn5yv8lTGenWogpL7lrv6yKAYp20-UyKv-5smpiQlWgJtdZN1TNSvhKsgLTVAjYX4EGDoXEQujzrc3XKWb8Of3EzVCYzeM1HQMRn444UkGGGFtyXmXNOBgRLRQV2WqyJv5Y

## 🚀 Requisitos

- Docker

- Docker Compose

- Un host con acceso a tu clúster Proxmox VE

- Puerto libre 7655 para la interfaz web

## 📂 Archivo compose.yml

Ejemplo básico de configuración:

## ▶️ Puesta en marcha

- Crea una carpeta para tu despliegue:

- Guarda el archivo compose.yml en esa carpeta.

- Levanta el servicio:

- Accede a la interfaz web:

## ⚙️ Configuración

La primera vez que accedas, configura:

- Los nodos Proxmox que quieras monitorizar.

- Usuarios/API tokens para la conexión.

Toda la configuración se guarda en ./data, por lo que persistirá tras reinicios o actualizaciones.

## 🔧 Gestión de contenedores

- Detener

- Reiniciar

- Ver logs

## 📖 Recursos adicionales

- [Repositorio oficial de Pulse](https://github.com/rcourtman/pulse)

- Documentación de Proxmox VE

- Docker Hub – rcourtman/pulse

👉 Con esta configuración tendrás un panel web ligero y persistente para monitorear tu clúster Proxmox desde cualquier navegador.

### Entradas populares de este blog

### [Cómo Instalar y configurar SERVIDOR VPN WIREGUARD en MIKROTIK 🔐 #VPN #Wireguard #Mikrotik #RouterOS](https://genbyte.blogspot.com/2023/01/como-instalar-y-configurar-servidor-vpn.html)

https://genbyte.blogspot.com/2023/01/como-instalar-y-configurar-servidor-vpn.html

Wireguard en Mikrotik Breve Explicación de Wireguard ¿Qué es WireGuard VPN? WireGuard es un nuevo protocolo de VPN. No se trata de un software, sino de un conjunto de instrucciones que permite crear VPNs de forma muy sencilla. Ha sido desarrollada como una alternativa a IPsec, OpenVPN y similares VPNs, pero más rápida y sencilla de usar. En esencia, WireGuard está basado en ideas del protocolo IPsec. WireGuard es una VPN extremadamente simple, pero rápida y moderna que utiliza criptografía de última generación. Su objetivo es ser más rápido, más simple, y más versátil que IPSec, evitando al mismo tiempo el enorme dolor de cabeza (sobre todo en redes con NAT). Pretende ser considerablemente más eficaz que OpenVPN. WireGuard está diseñado como una VPN de propósito general para ejecutarse en interfaces embebidas, apto para muchas circunstancias diferentes. Se ejecuta sobre el protocolo UDP, por lo tanto es considerado un túnel de capa 3. ¿Cómo funciona Wireguard VPN? WireGuard es un proto...

### [Cómo instalar y configurar DSM SYNOLOGY 7.2.2 en PC | Guía completa, instalación, RAID 1, SMB](https://genbyte.blogspot.com/2024/12/como-instalar-y-configurar-dsm-synology.html)

https://genbyte.blogspot.com/2024/12/como-instalar-y-configurar-dsm-synology.html

Instalación y puesta en marcha de Synology DSM 7.2.2 en PC Vídeo ACTUALIZADO, NUEVA VERSIÓN DEL ARC LOADER:  https://youtu.be/LgghogL-UCA https://genbyte.blogspot.com/2025/08/como-convertir-pc-en-synlogy-con-6-tb.html ----- Proceso de instalación y puesta en marcha de sistema operativo DSM Synology versión 7.2.2 en un PC, concretamente un HP 800 G1 EliteDesk. El PC tendrá 3 discos SSD, uno de 120 GB para el S.O. DSM, y otros dos de 240GB cada en RAID 1 para los Datos. Los 3 dicos duros conectados al PC mediante cables SATA. Lo primero que necesitamos es descargar la imagen bootloader ARC, desde el siguiente repositorio de Gothub, también necesitamos Rufus, en este momento, es la versión 4.6. Imagen ARC:  https://github.com/AuxXxilium/arc Imagen usado en el vídeo 1.1.29:  https://github.com/AuxXxilium/arc/releases/tag/1.1.29 Rufus:  https://rufus.ie/es/ Después de descargar la imagen ARC.img, conectamos nuestro primer disco SSD de 120GB por cable o conector SATA-USB y...

### [Cómo INSTALAR y CONFIGURAR OpenVPN en MIKROTIK. Guía completa paso a paso.](https://genbyte.blogspot.com/2024/10/como-instalar-y-configurar-openvpn-en.html)

https://genbyte.blogspot.com/2024/10/como-instalar-y-configurar-openvpn-en.html

Cómo INSTALAR y CONFIGURAR OpenVPN en MIKROTIK. Guía completa paso a paso. Vídeo tutorial paso a paso en Youtube Desarrollo Ilustración: Diagrama RED Creación de Redes (Address) ----------------------------------------------- WAN 192.168.1.0/24 LAN 192.168.88.0/24 VPN 192.168.100.0/24 Creación del Rango VPN ------------------------ 192.168.100.1 - 192.168.100.100 Creación de los Certificados ------------------------------- Los certificados que vamos a crear a continuación tendrán una validez de 10 años; days-valid=3650 Crear certificado CA ---------------------- /certificate add name=CA-tpl country=\"\" state=\"\" locality=\"\" organization=\"\" unit=\"\" common-name=\"CA\" key-size=4096 days-valid=3650 key-usage=crl-sign,key-cert-sign /certificate sign CA-tpl ca-crl-host=127.0.0.1 name=\"CA\" Crear certificado Server -------------------------- /certificate add name=SERVER-tpl country=\"\" state=\"\" locality=...