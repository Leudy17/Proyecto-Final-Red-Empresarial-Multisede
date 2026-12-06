# 10. Pruebas y evidencias

| # | Prueba | Equipo | Resultado | Captura |
|---|---|---|---|---|
| 1 | Vecinos OSPF | R-HQ | FULL con 3.3.3.1 (R-ROM, Tunnel1) y 1.1.1.3 (DSW2-HQ, Et0/2) | ![](../capturas/01%20OSPF%20vecinos%20R-HQ.png) |
| 2 | Rutas OSPF | R-HQ | Aprende las VLAN de HQ por DSW2-HQ y La Romana (172.16.48.0/23) como IA por Tunnel1 | ![](../capturas/02%20Rutas%20OSPF%20R-HQ.png) |
| 3 | NAT estático | R-HQ | 172.16.24.12 se publica como 130.0.0.3 | ![](../capturas/03%20NAT%20R-HQ.png) |
| 4 | HSRP Santiago | DSW1-STI | Activo en VLAN 10, 20, 40 y 99; en espera en 15 y 30 | ![](../capturas/04%20HSRP%20DSW1-STI.png) |
| 5 | HSRP HQ | DSW1-HQ | Activo en VLAN 10, 20, 40, 60 y 99; en espera en 15, 30 y 50 | ![](../capturas/05%20HSRP%20DSW1-HQ.png) |
| 6 | EtherChannel Santiago | DSW1-STI | Po1 (SU) con LACP, Et0/1 y Et0/2 en P | ![](../capturas/06%20EtherChannel%20DSW1-STI.png) |
| 7 | EtherChannel HQ | DSW1-HQ | Po1 (SU) con LACP, Et0/1 y Et0/2 en P | ![](../capturas/07%20EtherChannel%20DSW1-HQ.png) |
| 8 | Salida a Internet | PCTIH2 (HQ) | DHCP 172.16.23.11/24 y ping a 8.8.8.8 con 5/5 respuestas | ![](../capturas/08%20Ping%20a%20Internet%20PCTIH2.png) |

El reparto de HSRP es de balanceo: cada switch es activo en unas VLAN y respaldo en otras. El ping a 8.8.8.8 responde con TTL 253, así que el tráfico sale por R-HQ hasta el ISP.

[⬅️ Volver al inicio](../README.md)
