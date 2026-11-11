# Topología y configuración

La topología de la Figura 1 se montó en Cisco Packet Tracer 9.0.1 con routers 2811, switches 2960 y un switch multicapa 3560-24PS en Madrid. Las VLAN viajan por troncales 802.1Q; INTERNET usa EIGRP y OSPFv2 con redistribución mutua, y la parte IPv6 usa OSPFv3.

## Equipos

| Zona | Equipos | Modelo |
| --- | --- | --- |
| DMZ | SW_DMZ, Web_Server, DNS_Server, Tracker_Server | 2960-24TT, Server-PT |
| Bogotá | R1_BOG, SW1, SW2, SW3, PC1–PC4, DHCP_Server, Printer0–1 | 2811, 2960-24TT |
| INTERNET | ISP_BOG, ISP_NET, ISP_FL, ISP_ESP | 2811 |
| Madrid | R2_ESP, MLSW_MAD, SW4, SW5, PC5–PC8, Printer2–3 | 2811, 3560-24PS, 2960-24TT |

**¿Por qué 3560 y no 3650?** El enunciado menciona el 3650, pero en Packet Tracer ese modelo no reenviaba tráfico IPv6 de tránsito entre sus SVI y el enlace a R2. El 3560-24PS es el que aparece en la Figura 1 y, con la plantilla `sdm prefer dual-ipv4-and-ipv6 routing`, enruta IPv6 sin problema.

## Configuración básica (todos los equipos)

```
hostname <nombre>
no ip domain-lookup
enable secret ********
service password-encryption
banner motd #Acceso restringido - PF RCD 2026-2 Grupo 6 (ecd.net)#
line console 0
 password ********
 login
 logging synchronous
line vty 0 4
 password ********
 login
```

Los puertos de switch sin uso quedan apagados (`shutdown`).

## VLAN y troncales (punto 5)

| VLAN | Nombre | BOG | MAD |
| --- | --- | --- | --- |
| 10 | GUEST | PC1, PC3 | PC5, PC8 |
| 20 | INTERNAL | PC2, PC4 | PC6, PC7 |
| 30 | SERVER_PRINTER | DHCP_Server, Printer0, Printer1 | Printer2, Printer3 |
| 99 | NATIVE | Nativa de troncales y gestión de switches | Igual |

Los enlaces entre switches y hacia el router o MLSW son troncales 802.1Q [12] con VLAN nativa 99 y solo las VLAN 10, 20, 30 y 99 permitidas:

```
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,99
```

**¿Cómo se comunican las VLAN entre sí (inter-VLAN)?**
- **Bogotá: router-on-a-stick.** R1_BOG tiene una subinterfaz por VLAN sobre Fa0/1:
  ```
  interface FastEthernet0/1.20
   encapsulation dot1Q 20
   ipv6 address FE80::1 link-local
   ipv6 address 2001:1200:EA16:20::1/64
  ```
- **Madrid: SVI en el MLSW.** El switch de capa 3 enruta entre VLAN sin salir a un router, lo que libera el enlace hacia R2_ESP:
  ```
  sdm prefer dual-ipv4-and-ipv6 routing
  ipv6 unicast-routing
  interface Vlan20
   ipv6 address FE80::1 link-local
   ipv6 address 2001:1200:EB26:20::1/64
  interface FastEthernet0/1
   no switchport
   ipv6 address 2001:1200:EB26:1::2/64
  ```

**Comparación:** el router-on-a-stick usa un solo enlace para todas las VLAN, que se vuelve cuello de botella; las SVI de un switch L3 enrutan por hardware y escalan mejor. En Bogotá se respetó la topología del enunciado (router 2811 sin switch L3).

## Enrutamiento (punto 5)

**¿En qué interfaces va cada protocolo?**

| Dominio | Protocolo | Routers / interfaces |
| --- | --- | --- |
| INTERNET norte (ISP_BOG – ISP_NET – ISP_ESP) | EIGRP AS 100 (IPv4) | Enlaces 86.106.82.0/30 y .4/30 |
| INTERNET sur (ISP_BOG – ISP_FL – ISP_ESP, ISP_NET – ISP_FL) | OSPFv2 área 0 (IPv4) | Enlaces .8/30, .12/30 y .16/30 |
| Redistribución | EIGRP ↔ OSPF | ISP_BOG, ISP_NET e ISP_ESP |
| Toda la parte IPv6 (DMZ, BOG, túnel, MAD) | OSPFv3 proceso 1, área 0 | R1_BOG, ISP_BOG, Tunnel0, ISP_ESP, R2_ESP, MLSW_MAD |

Redistribución mutua en los routers de borde entre dominios:

```
router eigrp 100
 network 86.106.82.0 0.0.0.3
 redistribute ospf 1 metric 1544 2000 255 1 1500
router ospf 1
 router-id 2.2.2.2
 network 86.106.82.8 0.0.0.3 area 0
 redistribute eigrp 100 subnets
```

OSPFv3 con interfaces pasivas hacia las LAN, para no enviar hellos a los usuarios:

```
ipv6 unicast-routing
ipv6 router ospf 1
 router-id 1.1.1.1
 passive-interface FastEthernet0/1.10
interface Serial0/2/0
 ipv6 ospf 1 area 0
```

**¿Por qué OSPF/EIGRP y no RIP?** RIP mide solo saltos (máximo 15) y converge lento. OSPF elige por costo según el ancho de banda [10] y EIGRP usa una métrica compuesta con rutas de respaldo precalculadas [11]. OSPFv3 [9] se eligió para IPv6 porque es estándar abierto y funciona igual en el 2811 y en el 3560.

## Evidencias

VLAN y troncales en SW1 (BOG) y SW4 (MAD):

![SW1](images/sw1_vlan_trunk.png)
![SW4](images/sw4_vlan_trunk.png)

Vecinos EIGRP y OSPF en ISP_BOG, y tabla de rutas IPv4 con rutas D (EIGRP) y O (OSPF):

![Vecinos ISP_BOG](images/isp_bog_vecinos.png)
![Rutas ISP_BOG](images/isp_bog_ip_route.png)

Tabla IPv6 de R1_BOG: las redes de Madrid (2001:1200:EB26::) llegan como rutas O de OSPFv3, y el vecino OSPFv3 2.2.2.2 está en FULL:

![Rutas IPv6 R1_BOG](images/r1bog_ipv6_route.png)
![Vecino OSPFv3](images/r1bog_ospfv3_vecino.png)

Las configuraciones completas de cada equipo están en los archivos `*_running-config.txt` entregados (punto 10).
