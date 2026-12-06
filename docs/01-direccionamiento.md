# 01. Direccionamiento

## Sedes
| Sede | Red | Área OSPF |
|---|---|---|
| Santo Domingo (HQ) | 172.16.0.0/19 | 0 |
| Santiago | 172.16.32.0/20 | 1 |
| La Romana | 172.16.48.0/23 | 2 |

## Enlaces
| Enlace | Red |
|---|---|
| R-ISP a R-HQ | 130.0.0.0/29 |
| R-ISP a R-STI | 130.0.0.8/30 |
| R-ISP a R-ROM | 130.0.0.12/30 |
| R-HQ a DSW1-HQ | 172.16.24.96/30 |
| R-HQ a DSW2-HQ | 172.16.24.100/30 |
| R-STI a DSW1-STI | 172.16.47.32/30 |
| R-STI a DSW2-STI | 172.16.47.36/30 |
| Tunnel0 (HQ a Santiago) | 172.16.250.0/30 |
| Tunnel1 (HQ a La Romana) | 172.16.250.4/30 |

[⬅️ Volver al inicio](../README.md)
