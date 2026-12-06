<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:040A1E,50:0E3090,100:1458FF&height=180&section=header&text=RED%20EMPRESARIAL%20MULTISEDE&fontSize=40&fontColor=FFFFFF&fontAlignY=40&desc=VLANs%20%C2%B7%20HSRP%20%C2%B7%20EtherChannel%20%C2%B7%20OSPFv2%20%C2%B7%20IPsec%20%C2%B7%20ACLs&descAlignY=65">

<img src="https://img.shields.io/badge/ITLA-REDES_Y_SEGURIDAD-1458FF?style=for-the-badge&labelColor=040A1E">
<img src="https://img.shields.io/badge/PLATAFORMA-PNETLAB-0E3090?style=for-the-badge&labelColor=040A1E">
<img src="https://img.shields.io/badge/OSPFv2-MULTIÁREA-1458FF?style=for-the-badge&labelColor=040A1E">
<img src="https://img.shields.io/badge/HSRP-GATEWAY_REDUNDANTE-0E3090?style=for-the-badge&labelColor=040A1E">
<img src="https://img.shields.io/badge/RAPID--PVST%2B-STP-1458FF?style=for-the-badge&labelColor=040A1E">
<img src="https://img.shields.io/badge/IPSEC-GRE_VPN-0E3090?style=for-the-badge&labelColor=040A1E">
<img src="https://img.shields.io/badge/ACLs-SEGURIDAD-EB2332?style=for-the-badge&labelColor=040A1E">

**Profesor:** Onel Luis Pelegrino | **Materia:** Conmutación y Enrutamiento (TI-203) | **Proyecto Final**

</div>

---

## 🎯 ¿De qué trata?

Red para una **empresa multisede**, segura, redundante y escalable:

| 🧩 Pilar | 🔧 Tecnología |
|---|---|
| Segmentación por departamento | VLANs + troncales 802.1Q |
| Gateway siempre disponible | HSRP |
| Enlaces redundantes | EtherChannel (LACP) + Rapid-PVST+ |
| Enrutamiento interior | OSPFv2 multiárea + ruta por defecto |
| Conexión entre sedes | GRE sobre IPsec |
| Salida a Internet | NAT/PAT |
| Control de accesos | ACLs, SSH, AAA, DHCP snooping, DAI |

---

## 👥 Equipo de trabajo

| 👤 Integrante | 🆔 Matrícula | 🛠️ Aporte principal |
|---|---|---|
| Leudy Sariel Abreu Núñez | 2025-2394 | Diseño de la topología, configuración e implementación y documentación del proyecto |
| Eimy Camila Herasme Fortuna (líder) | 2025-0505 | Líder del equipo designada por el profesor; organizó la exposición, asignó los temas y revisó el trabajo durante su desarrollo |
| Joel Orlando Lara Melo | 2025-2678 | Exposición del tema asignado |
| José Abel Pichardo Díaz | 2024-0439 | Exposición del tema asignado |
| Jesús Daniel Vásquez Bonilla | 2025-1338 | Exposición del tema asignado |
| Jeison Roniel Baez Castillo | 2025-0063 | Exposición del tema asignado |

---

## 🗺️ Topología

<div align="center">
<img width="90%" src="img/topologia/topologia.png" alt="Topología">
<br><sub>Figura 1. Topología implementada en PNETLab</sub>
</div>

| 🖥️ Equipo | Rol |
|---|---|
| **R-ISP** | Internet simulado (`130.0.0.0/27`) |
| **R-HQ** | Borde de Santo Domingo y extremo de los dos túneles |
| **DSW1-HQ / DSW2-HQ** | Distribución con EtherChannel Po1 (LACP) |
| **ASW-A1 a A6** | Acceso de la sede central |
| **SW-DC1 / SW-DC2** | Centro de datos (VLAN 60) |
| **R-STI, DSW1/2-STI, ASW-S1 a S4** | Sede Santiago |
| **R-ROM, SW1-ROM, SW2-ROM** | Sede La Romana |

➡️ Diagrama lógico en [`docs/00-arquitectura.md`](docs/00-arquitectura.md)

---

## 📚 Documentación por tema

| # | 📄 Documento | Qué encontrarás |
|---|---|---|
| 00 | [Arquitectura](docs/00-arquitectura.md) | Diagramas lógicos y flujo entre sedes |
| 01 | [Direccionamiento](docs/01-direccionamiento.md) | VLSM con 40 % de crecimiento y enlaces |
| 02 | [VLANs y troncales](docs/02-vlans.md) | VLAN por sede, nativa y estacionamiento |
| 03 | [EtherChannel y STP](docs/03-etherchannel-stp.md) | Redundancia de capa 2 |
| 04 | [HSRP](docs/04-hsrp.md) | Gateways virtuales y failover |
| 05 | [OSPF e Internet](docs/05-ospf-nat.md) | Multiárea, ruta por defecto y NAT/PAT |
| 06 | [WAN y VPN](docs/06-vpn.md) | GRE sobre IPsec y comparativa WAN |
| 07 | [Seguridad y ACLs](docs/07-seguridad-acl.md) | SSH, AAA, capa 2 y matriz de accesos |
| 08 | [Servicios](docs/08-servicios.md) | DNS, DHCP, web, correo, NFS/RADIUS |
| 09 | [Operación](docs/09-operacion.md) | QoS, NTP, Syslog, SNMP, TFTP y virtualización |
| 10 | [Pruebas y evidencias](docs/10-pruebas.md) | Tabla de pruebas con capturas |
| 11 | [Errores y soluciones](docs/11-problemas.md) | Bitácora por capas |

---

## 🗃️ Archivos del proyecto

| 📁 Carpeta | Contenido |
|---|---|
| [`configs/`](configs/) | ⚙️ **Scripts de configuración** por equipo |
| [`running-configs/`](running-configs/) | 💾 **Running-config final** de los 41 equipos (routers, switches y PCs) |
| [`comandos/`](comandos/) | ⌨️ Comandos de verificación, failover y seguridad |
| [`capturas/`](capturas/) | 📸 Evidencias por prueba |
| [`automatizacion/`](automatizacion/) | 🤖 Script de respaldo y su salida |
| [`img/topologia/`](img/topologia/) | 🖼️ Imagen de la topología |
| [`docs/`](docs/) | 📄 Documentación por tema e informe |

---

<div align="center">

🎓 **Instituto Tecnológico de Las Américas (ITLA)**
*Conmutación y Enrutamiento (TI-203) · Empresa Eimy Tech RD*

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:040A1E,50:0E3090,100:1458FF&height=100&section=footer">

</div>
