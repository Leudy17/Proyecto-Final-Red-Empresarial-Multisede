# 00. Arquitectura

![Topología](../img/topologia/topologia.png)

```mermaid
graph TD
  ISP[R-ISP] --- HQ[R-HQ]
  ISP --- STI[R-STI]
  ISP --- ROM[R-ROM]
  HQ -. Tunnel0 GRE/IPsec .- STI
  HQ -. Tunnel1 GRE/IPsec .- ROM
  HQ --- D1[DSW1-HQ]
  HQ --- D2[DSW2-HQ]
  D1 === D2
  D1 & D2 --- A[ASW-A1 a A6]
  D1 & D2 --- DC[SW-DC1 y SW-DC2]
  STI --- S1[DSW1-STI]
  STI --- S2[DSW2-STI]
  S1 === S2
  S1 & S2 --- AS[ASW-S1 a S4]
  ROM --- R1[SW1-ROM] === R2[SW2-ROM]
```

[⬅️ Volver al inicio](../README.md)
