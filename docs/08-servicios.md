# 08. Servicios

| Servidor | IP | Servicio |
|---|---|---|
| SRV-DC1 | 172.16.24.10 | DNS (bind9) |
| SRV-DC1 | 172.16.24.11 | DHCP (isc-dhcp-server) |
| SRV-DC1 | 172.16.24.12 | Web (nginx) |
| SRV-DC2 | 172.16.24.13 | Correo (postfix y dovecot) |
| SRV-DC2 | 172.16.24.14 | RADIUS (freeradius) y NFS |
| SRV-DC2 | 172.16.24.15 | Syslog, NTP y TFTP |

Dominio: `eimytech.com.do`. Scripts en [`configs/23-SRV-DC1.txt`](../configs/23-SRV-DC1.txt) y [`configs/24-SRV-DC2.txt`](../configs/24-SRV-DC2.txt).

[⬅️ Volver al inicio](../README.md)
