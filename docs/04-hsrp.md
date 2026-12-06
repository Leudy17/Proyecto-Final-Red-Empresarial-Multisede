# 04. HSRP
HSRPv2 con autenticación MD5, `preempt delay minimum 30` y seguimiento del enlace al router (decremento 20). La IP virtual termina en `.1` de la SVI (en gestión de HQ: 172.16.24.65).

## Santiago (activo con prioridad 110)
| VLAN | IP virtual | Activo |
|---|---|---|
| 10 | 172.16.32.1 | DSW1-STI |
| 15 | 172.16.36.1 | DSW2-STI |
| 20 | 172.16.40.1 | DSW1-STI |
| 30 | 172.16.44.1 | DSW2-STI |
| 40 | 172.16.46.1 | DSW1-STI |
| 99 | 172.16.47.1 | DSW1-STI |

## Sede central (HQ)
| VLAN | IP virtual | Activo (prioridad 110) |
|---|---|---|
| 10 | 172.16.0.1 | DSW1-HQ |
| 15 | 172.16.8.1 | DSW2-HQ |
| 20 | 172.16.16.1 | DSW1-HQ |
| 30 | 172.16.20.1 | DSW2-HQ |
| 40 | 172.16.22.1 | DSW1-HQ |
| 50 | 172.16.23.1 | DSW2-HQ |
| 60 | 172.16.24.1 | DSW1-HQ |
| 99 | 172.16.24.65 | DSW1-HQ |

Fuente: `running-configs/`.

[⬅️ Volver al inicio](../README.md)
