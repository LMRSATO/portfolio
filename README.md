<div align="center">

# Lautaro Rojas

### Técnico en Administración de Sistemas Informáticos en Red (ASIR)

Redes · Sistemas · Virtualización · Seguridad

![Ubicación](https://img.shields.io/badge/Málaga-España-1f3864?style=for-the-badge)
![Estado](https://img.shields.io/badge/ASIR-En_formación-4d97ff?style=for-the-badge)
[![Email](https://img.shields.io/badge/Email-lmr.lautaro@hotmail.com-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:lmr.lautaro@hotmail.com)

</div>

---

## Sobre mí

Estudiante de 2º de ASIR en Digitech FP. Me enfoco en redes, sistemas, administración de servidores, virtualización y monitorización. En este repositorio reúno los proyectos y prácticas que he montado y documentado durante el ciclo, con configuraciones reales, pruebas y resolución de incidencias.

---

## Proyecto destacado

### Sistema híbrido de despliegue automatizado, alta disponibilidad y detección de amenazas con Machine Learning

`Proyecto final de ASIR` `En desarrollo`

Infraestructura que combina servidores locales y en la nube, mantiene los servicios funcionando aunque falle un equipo y detecta accesos sospechosos de forma automática.

| Componente | Implementación |
|---|---|
| Entorno híbrido | Servidor Proxmox local y VPS Ubuntu con IP pública, conectados por SSH con claves Ed25519 |
| Gestión de usuarios | Windows Server 2022 como controlador de dominio (Active Directory), con GPO de auditoría de inicios de sesión y bloqueo de USB |
| Contenedores | Ubuntu Server con Docker |
| Alta disponibilidad | Clúster PostgreSQL de 3 nodos con Patroni, HAProxy y etcd |
| Seguridad con Machine Learning | Análisis de los registros de acceso con Scikit-Learn (Isolation Forest) para detectar anomalías |

![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

---

## Informes de prácticas

### Servidores DHCP, DNS y FTP en Windows Server y Ubuntu Server

**[Ver informe completo (PDF)](examen_WIN_LIN.pdf)**

Cuando un ordenador se conecta a una red, alguien le asigna una dirección, alguien traduce los nombres que escribimos a esas direcciones y alguien guarda los archivos compartidos. En este proyecto monté desde cero los servidores que hacen ese trabajo.

| Servicio | Qué hace |
|---|---|
| **DHCP** | Reparte automáticamente las direcciones a cada equipo, con reservas fijas para los servidores |
| **DNS** | Traduce nombres a direcciones. Dos servidores que se copian entre sí: si uno se apaga, el otro sigue respondiendo |
| **FTP** | Carpeta compartida con permisos por usuario: profesores con lectura y escritura, alumnos solo lectura |

Montaje completo en las dos plataformas sobre máquinas virtuales Hyper-V. El informe incluye la configuración paso a paso, las pruebas y los problemas encontrados con su solución.

![Windows Server](https://img.shields.io/badge/Windows_Server_2022-0078D4?style=flat-square)
![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Hyper-V](https://img.shields.io/badge/Hyper--V-5E5E5E?style=flat-square)
![BIND9](https://img.shields.io/badge/BIND9-1f3864?style=flat-square)

---

## Otras prácticas realizadas

| Área | Práctica |
|---|---|
| Active Directory | Dominio, unidades organizativas, usuarios, grupos y directivas de grupo (GPO) |
| Windows Server Core | Controlador de dominio con DHCP y salida a Internet para los clientes |
| Almacenamiento | RAID 5 y cuotas de disco por usuario en Windows Server Core 2022 |
| DHCP | Varias subredes, rangos y reservas en Windows Server y en Ubuntu Server |
| DNS | BIND9 con zonas directa e inversa y servidor maestro y esclavo |
| Acceso remoto | SSH a Windows Server y Ubuntu Server en Hyper-V |
| Servidor web | Instalación manual de WordPress sobre LAMP en Ubuntu Server |
| Ciberseguridad | Conexión por VPN (OpenVPN) desde Kali Linux a laboratorios de TryHackMe |
| Redes Cisco | VLAN, enrutamiento entre VLAN, OSPF, EIGRP, BGP, listas de control de acceso (ACL) y STP |
| Bases de datos | PostgreSQL (funciones, triggers, transacciones) y MongoDB |
| Análisis de datos | Dashboard de ventas en Tableau |

---

## Tecnologías

**Sistemas operativos**

![Windows Server](https://img.shields.io/badge/Windows_Server_2022-0078D4?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu_Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Linux Mint](https://img.shields.io/badge/Linux_Mint-87CF3E?style=for-the-badge&logo=linuxmint&logoColor=white)

**Virtualización y contenedores**

![Hyper-V](https://img.shields.io/badge/Hyper--V-5E5E5E?style=for-the-badge)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Servicios**

![Active Directory](https://img.shields.io/badge/Active_Directory-1f3864?style=for-the-badge)
![DHCP](https://img.shields.io/badge/DHCP-1f3864?style=for-the-badge)
![DNS](https://img.shields.io/badge/DNS_BIND9-1f3864?style=for-the-badge)
![FTP](https://img.shields.io/badge/FTP_IIS_·_vsftpd-1f3864?style=for-the-badge)
![SSH](https://img.shields.io/badge/SSH-1f3864?style=for-the-badge)
![LAMP](https://img.shields.io/badge/LAMP-1f3864?style=for-the-badge)

**Redes**

![Cisco](https://img.shields.io/badge/Cisco_IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)

**Bases de datos**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

**Otros**

![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge)

---

## Certificaciones y formación

| Formación | Detalle |
|---|---|
| Técnico Superior en ASIR | Digitech FP, Málaga · en curso |
| Cisco CCNA | Certificación |
| Docker y Proxmox | Formación complementaria |

---

<div align="center">

**¿Hablamos?**

[![Email](https://img.shields.io/badge/Escríbeme-lmr.lautaro@hotmail.com-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:lmr.lautaro@hotmail.com)

</div>
