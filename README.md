# 06 — DMVPN Fase 2 Hub-and-Spoke con IKEv1 y EIGRP

> **Laboratorio de Redes y VPN** | PNetLab + Cisco IOSv
> 📌 Matrícula: 20231310 — Eliezer Junior Genao — ITLA 2026

---

## Índice

1. [Objetivo del laboratorio](#1-objetivo-del-laboratorio)
2. [Objetivo de la VPN](#2-objetivo-de-la-vpn)
3. [Conceptos clave](#3-conceptos-clave)
4. [Parámetros de configuración](#4-parámetros-de-configuración)
5. [Documentación de la red](#5-documentación-de-la-red)
6. [Scripts de configuración](#6-scripts-de-configuración)
7. [Verificación y funcionamiento](#7-verificación-y-funcionamiento)
8. [Capturas de pantalla](#8-capturas-de-pantalla)
9. [Archivos del repositorio](#9-archivos-del-repositorio)

---

## 1. Objetivo del laboratorio

Demostrar la implementación de una red **DMVPN (Dynamic Multipoint VPN) Fase 2** con 1 Hub y 2 Spokes, usando **IKEv1**, **mGRE** (Multipoint GRE), **NHRP** (Next Hop Resolution Protocol) y **EIGRP** como protocolo de enrutamiento dinámico.

La característica principal de la **Fase 2** es que los Spokes pueden establecer **túneles directos entre sí** sin pasar por el Hub, gracias a NHRP redirect y la preservación del next-hop en EIGRP.

---

## 2. Objetivo de la VPN

| Campo | Detalle |
|-------|---------|
| **Tipo** | Hub-and-Spoke punto a multipunto |
| **Fase DMVPN** | Fase 2 |
| **Protocolo Fase 1** | IKEv1 |
| **Encapsulación** | mGRE (Multipoint GRE) |
| **NHRP** | Network-id 1, auth DMVPN_AUTH |
| **Enrutamiento** | EIGRP AS 1 |
| **Spokes directos** | Sí (atributo D en show dmvpn) |

---

## 3. Conceptos clave

### Tecnologías que conforman DMVPN

```
DMVPN = mGRE + NHRP + IPSec
         │       │       │
         │       │       └── Cifrado (IKEv1)
         │       └────────── Resolución de direcciones
         └────────────────── Túnel multipunto
```

### ¿Qué es mGRE?

Una sola interfaz Tunnel puede manejar múltiples peers simultáneamente. En GRE tradicional se necesita un túnel por cada par de routers. En mGRE, todos los Spokes comparten la misma interfaz Tunnel0 del Hub.

### ¿Qué es NHRP?

NHRP es el protocolo que permite a los Spokes:
1. Registrarse en el Hub (NHS - Next Hop Server)
2. Resolver la IP pública (NBMA) de otro Spoke
3. Establecer un túnel directo Spoke-to-Spoke

### Fase 2 — Tunnel directo Spoke-to-Spoke

```
ANTES (sin Fase 2):
VPC-B → Spoke1 → Hub → Spoke2 → VPC-C
         ↑ Todo el tráfico pasa por el Hub

DESPUÉS (Fase 2):
VPC-B → Spoke1 ─────────────────► Spoke2 → VPC-C
                 túnel directo
                 (NHRP atributo D)
```

### Comandos exclusivos de Fase 2 en Hub

```bash
# Evitar que EIGRP cambie el next-hop (necesario para Fase 2)
no ip split-horizon eigrp 1
no ip next-hop-self eigrp 1
```

### Flujo de formación de túnel Spoke-to-Spoke

```
1. VPC-B hace ping a VPC-C (Spoke1 → Spoke2)
2. Spoke1 envía tráfico al Hub (ruta inicial)
3. Hub detecta: este tráfico debería ir directamente
4. Hub envía NHRP Resolution Reply a Spoke1 con IP pública de Spoke2
5. Spoke1 negocia IKEv1 directamente con Spoke2
6. Túnel dinámico (D) se establece Spoke1 ↔ Spoke2
7. Tráfico fluye directo sin pasar por Hub
```

---

## 4. Parámetros de configuración

### IPSec IKEv1

| Parámetro | Valor |
|-----------|-------|
| Policy | 10 |
| Cifrado | AES-256 |
| Hash | SHA-256 |
| Auth | Pre-shared Key (wildcard 0.0.0.0) |
| Grupo DH | 14 |
| Lifetime | 86400 seg |
| PSK | `C1sc0VPN123!` address `0.0.0.0 0.0.0.0` |
| Transform-set modo | **transport** |

> **Nota importante:** Se usa `address 0.0.0.0 0.0.0.0` porque el Hub no conoce las IPs de todos los Spokes de antemano.

### NHRP

| Parámetro | Hub | Spoke |
|-----------|-----|-------|
| network-id | 1 | 1 |
| authentication | DMVPN_AUTH | DMVPN_AUTH |
| map multicast | dynamic | 20.23.13.1 |
| nhs | — | 10.0.0.1 |
| tunnel key | 1 | 1 |

### Tunnel0 mGRE

| Parámetro | Hub | Spoke1 | Spoke2 |
|-----------|-----|--------|--------|
| IP | 10.0.0.1/24 | 10.0.0.2/24 | 10.0.0.3/24 |
| Mode | gre multipoint | gre multipoint | gre multipoint |
| Source | e0/1 | e0/1 | e0/1 |

### EIGRP

| Parámetro | Valor |
|-----------|-------|
| AS | 1 |
| Redes anunciadas | 172.20.31.0/24, 172.20.10.0/24, 172.20.20.0/24, 10.0.0.0/24 |
| no auto-summary | sí |
| no split-horizon (Hub) | sí |
| no next-hop-self (Hub) | sí |

---

## 5. Documentación de la red

### Topología

```
          VPC-H (172.20.31.10)
               │
             SW-H
               │
          ┌────┴────┐
          │   R1    │  HUB
          │ 10.0.0.1│  172.20.31.1/24
          │20.23.13.1│
          └────┬────┘
               │
               │ e0/1
               │
          ┌────┴────┐
          │   ISP   │  e0/1: 20.23.13.2/30
          │         │  e0/0: 20.23.10.1/30
          │         │  e0/2: 20.23.14.1/30
          └──┬───┬──┘
             │   │
     ┌───────┘   └───────┐
     │                   │
┌────┴────┐         ┌────┴────┐
│   R2    │ Spoke1  │   R3    │ Spoke2
│10.0.0.2 │         │10.0.0.3 │
│20.23.10.2│        │20.23.14.2│
└────┬────┘         └────┬────┘
     │                   │
   SW-B               SW-C
     │                   │
  VPC-B              VPC-C
172.20.10.10      172.20.20.10

◄═══ mGRE Hub↔Spoke (IPSec IKEv1) ═══►
◄═══ Túnel directo Spoke↔Spoke (Fase 2) ═══►
```

### Tabla de direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Máscara | Descripción |
|-------------|----------|-------------|---------|-------------|
| R1 (Hub) | e0/0 | 172.20.31.1 | /24 | LAN Hub |
| R1 (Hub) | e0/1 | 20.23.13.1 | /30 | WAN hacia ISP |
| R1 (Hub) | Tunnel0 | 10.0.0.1 | /24 | mGRE DMVPN |
| ISP | e0/1 | 20.23.13.2 | /30 | Hacia Hub |
| ISP | e0/0 | 20.23.10.1 | /30 | Hacia Spoke1 |
| ISP | e0/2 | 20.23.14.1 | /30 | Hacia Spoke2 |
| R2 (Spoke1) | e0/0 | 172.20.10.1 | /24 | LAN Spoke1 |
| R2 (Spoke1) | e0/1 | 20.23.10.2 | /30 | WAN hacia ISP |
| R2 (Spoke1) | Tunnel0 | 10.0.0.2 | /24 | mGRE DMVPN |
| R3 (Spoke2) | e0/0 | 172.20.20.1 | /24 | LAN Spoke2 |
| R3 (Spoke2) | e0/1 | 20.23.14.2 | /30 | WAN hacia ISP |
| R3 (Spoke2) | Tunnel0 | 10.0.0.3 | /24 | mGRE DMVPN |
| VPC-H | eth0 | 172.20.31.10 | /24 | Host Hub |
| VPC-B | eth0 | 172.20.10.10 | /24 | Host Spoke1 |
| VPC-C | eth0 | 172.20.20.10 | /24 | Host Spoke2 |

### Plataforma PNetLab

| Componente | Imagen | Cantidad |
|------------|--------|----------|
| R1, R2, R3, ISP | vios-adventerprisek9 | 4 |
| SW-H, SW-B, SW-C | vios_l2-adventerprisek9 | 3 |
| VPC-H, VPC-B, VPC-C | VPC nativo PNetLab | 3 |

---

## 6. Scripts de configuración

### 6.1 ISP

```bash
enable
configure terminal
hostname ISP
no ip domain-lookup

interface ethernet0/1
 ip address 20.23.13.2 255.255.255.252
 no shutdown

interface ethernet0/0
 ip address 20.23.10.1 255.255.255.252
 no shutdown

interface ethernet0/2
 ip address 20.23.14.1 255.255.255.252
 no shutdown

end
write memory
```

### 6.2 R1 — HUB

```bash
enable
configure terminal
hostname R1-Hub
no ip domain-lookup

interface ethernet0/0
 description LAN-Hub
 ip address 172.20.31.1 255.255.255.0
 no shutdown

interface ethernet0/1
 description WAN-hacia-ISP
 ip address 20.23.13.1 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 20.23.13.2

! --- IKEv1 con wildcard (acepta cualquier Spoke) ---
crypto isakmp policy 10
 encr aes 256
 hash sha256
 authentication pre-share
 group 14
 lifetime 86400

crypto isakmp key C1sc0VPN123! address 0.0.0.0 0.0.0.0

crypto ipsec transform-set TS_DMVPN esp-aes 256 esp-sha256-hmac
 mode transport

crypto ipsec profile DMVPN_PROFILE
 set transform-set TS_DMVPN

! --- TUNNEL0 mGRE HUB ---
interface tunnel0
 description DMVPN-Fase2-Hub
 ip address 10.0.0.1 255.255.255.0
 no ip redirects
 ip nhrp authentication DMVPN_AUTH
 ip nhrp network-id 1
 ip nhrp map multicast dynamic
 tunnel source ethernet0/1
 tunnel mode gre multipoint
 tunnel key 1
 tunnel protection ipsec profile DMVPN_PROFILE
 no ip split-horizon eigrp 1
 no ip next-hop-self eigrp 1
 no shutdown

! --- EIGRP ---
router eigrp 1
 network 172.20.31.0 0.0.0.255
 network 10.0.0.0 0.0.0.255
 no auto-summary

end
write memory
```

### 6.3 R2 — Spoke 1

```bash
enable
configure terminal
hostname R2-Spoke1
no ip domain-lookup

interface ethernet0/0
 description LAN-Spoke1
 ip address 172.20.10.1 255.255.255.0
 no shutdown

interface ethernet0/1
 description WAN-hacia-ISP
 ip address 20.23.10.2 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 20.23.10.1

crypto isakmp policy 10
 encr aes 256
 hash sha256
 authentication pre-share
 group 14
 lifetime 86400

crypto isakmp key C1sc0VPN123! address 0.0.0.0 0.0.0.0

crypto ipsec transform-set TS_DMVPN esp-aes 256 esp-sha256-hmac
 mode transport

crypto ipsec profile DMVPN_PROFILE
 set transform-set TS_DMVPN

interface tunnel0
 description DMVPN-Fase2-Spoke1
 ip address 10.0.0.2 255.255.255.0
 no ip redirects
 ip nhrp authentication DMVPN_AUTH
 ip nhrp network-id 1
 ip nhrp map 10.0.0.1 20.23.13.1
 ip nhrp map multicast 20.23.13.1
 ip nhrp nhs 10.0.0.1
 tunnel source ethernet0/1
 tunnel mode gre multipoint
 tunnel key 1
 tunnel protection ipsec profile DMVPN_PROFILE
 no shutdown

router eigrp 1
 network 172.20.10.0 0.0.0.255
 network 10.0.0.0 0.0.0.255
 no auto-summary

end
write memory
```

### 6.4 R3 — Spoke 2

```bash
enable
configure terminal
hostname R3-Spoke2
no ip domain-lookup

interface ethernet0/0
 description LAN-Spoke2
 ip address 172.20.20.1 255.255.255.0
 no shutdown

interface ethernet0/1
 description WAN-hacia-ISP
 ip address 20.23.14.2 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 20.23.14.1

crypto isakmp policy 10
 encr aes 256
 hash sha256
 authentication pre-share
 group 14
 lifetime 86400

crypto isakmp key C1sc0VPN123! address 0.0.0.0 0.0.0.0

crypto ipsec transform-set TS_DMVPN esp-aes 256 esp-sha256-hmac
 mode transport

crypto ipsec profile DMVPN_PROFILE
 set transform-set TS_DMVPN

interface tunnel0
 description DMVPN-Fase2-Spoke2
 ip address 10.0.0.3 255.255.255.0
 no ip redirects
 ip nhrp authentication DMVPN_AUTH
 ip nhrp network-id 1
 ip nhrp map 10.0.0.1 20.23.13.1
 ip nhrp map multicast 20.23.13.1
 ip nhrp nhs 10.0.0.1
 tunnel source ethernet0/1
 tunnel mode gre multipoint
 tunnel key 1
 tunnel protection ipsec profile DMVPN_PROFILE
 no shutdown

router eigrp 1
 network 172.20.20.0 0.0.0.255
 network 10.0.0.0 0.0.0.255
 no auto-summary

end
write memory
```

---

## 7. Verificación y funcionamiento

```bash
# Ver todos los peers NHRP registrados (en Hub)
show ip nhrp

# Ver estado DMVPN — atributo D confirma Fase 2
show dmvpn

# Ver vecinos EIGRP formados
show ip eigrp neighbors

# Ver rutas aprendidas dinámicamente
show ip route eigrp

# Ver Fase 1 IKEv1
show crypto isakmp sa
```

### Salida esperada — show dmvpn en Spoke1

```
Interface: Tunnel0, IPv4 NHRP Details
Type:Spoke, NHRP Peers:2,

 # Ent  Peer NBMA Addr  Peer Tunnel Add  State  UpDn Tm  Attrb
 -----  ---------------  ---------------  -----  --------  -----
     1  20.23.13.1       10.0.0.1         UP     00:05:10  S
     1  20.23.14.2       10.0.0.3         UP     00:01:22  D   ← Fase 2
```

> El atributo **D (Dynamic)** confirma que el túnel Spoke1↔Spoke2 se formó directamente, sin pasar por el Hub.

### Salida esperada — show ip route eigrp en Spoke1

```
D    172.20.31.0/24 [90/26905600] via 10.0.0.1, Tunnel0  (Hub)
D    172.20.20.0/24 [90/28185600] via 10.0.0.3, Tunnel0  (Spoke2 directo)
```

---

## 8. Capturas de pantalla

### 8.1 Topología en PNetLab
```
[CAPTURA 1] — Hub, 2 Spokes, ISP, switches y VPCs activos.
```
### 8.2 show dmvpn en Hub — 2 peers dinámicos
```
[CAPTURA 2] — R1# show dmvpn
Hub ve ambos Spokes con atributo D.
```
### 8.3 show dmvpn en Spoke1 — túnel directo a Spoke2
```
[CAPTURA 3] — R2# show dmvpn
Se observa peer hacia Hub (S) y peer hacia Spoke2 (D).
El atributo D confirma Fase 2.
```
### 8.4 show ip eigrp neighbors
```
[CAPTURA 4] — R1# show ip eigrp neighbors
Vecinos EIGRP formados sobre Tunnel0.
```
### 8.5 show ip route eigrp — rutas dinámicas
```
[CAPTURA 5] — R2# show ip route eigrp
Ruta 172.20.20.0/24 via 10.0.0.3 (Spoke2 directo, no Hub).
```
### 8.6 Ping VPC-B → VPC-C (Spoke-to-Spoke)
```
[CAPTURA 6] — VPC-B> ping 172.20.20.10
Tráfico entre Spokes sin pasar por Hub.
```

---

## 9. Archivos del repositorio

```
20231310_DMVPN-Fase2-IKEv1/
├── README.md
├── 20231310_DMVPN-Fase2-IKEv1_Documentacion.pdf
├── capturas/
│   ├── 01_topologia_pnetlab.png
│   ├── 02_dmvpn_hub.png
│   ├── 03_dmvpn_spoke1_D.png
│   ├── 04_eigrp_neighbors.png
│   ├── 05_ip_route_eigrp.png
│   └── 06_ping_spoke_to_spoke.png
└── scripts/
    ├── 20231310_DMVPN-Fase2-IKEv1_R1-Hub.txt
    ├── 20231310_DMVPN-Fase2-IKEv1_R2-Spoke1.txt
    ├── 20231310_DMVPN-Fase2-IKEv1_R3-Spoke2.txt
    └── 20231310_DMVPN-Fase2-IKEv1_ISP.txt
```

---

> 📹 **Video:** Ver `links.txt`
> 📄 **PDF:** `20231310_DMVPN-Fase2-IKEv1_Documentacion.pdf`

*Matrícula: 20231310 — Eliezer Junior Genao — ITLA 2026*
