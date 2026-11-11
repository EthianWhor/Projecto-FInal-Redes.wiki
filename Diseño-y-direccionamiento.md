# Diseño y direccionamiento

El esquema parte de los espacios que asigna la Figura 1 con **X = 6** (número del grupo). INTERNET usa IPv4 y todo lo demás IPv6. Cada VLAN recibe una /64 cuyo ID de subred es el mismo número de la VLAN, para que la dirección diga a qué VLAN pertenece.

## Preguntas guía del diseño

**¿Qué redes necesita la topología?**
- INTERNET (IPv4): 5 enlaces punto a punto entre ISP_BOG, ISP_NET, ISP_FL e ISP_ESP.
- Intranet BOG (IPv6): VLAN 10 (invitados), 20 (empleados), 30 (servidores e impresoras) y 99 (nativa y gestión).
- DMZ (IPv6): servidores Web, DNS y Tracker.
- Intranet MAD (IPv6): las mismas cuatro VLAN.
- Enlaces IPv6: R1_BOG–ISP_BOG, ISP_ESP–R2_ESP, R2_ESP–MLSW_MAD y el túnel ISP_BOG–ISP_ESP.
- Loopbacks IPv6 para los identificadores de los routers que hablan OSPFv3.

**¿Cuántos hosts por red?** Los enlaces punto a punto IPv4 necesitan 2 hosts, por eso usan /30 (2 utilizables). En IPv6 cada LAN usa /64, el tamaño estándar que exige SLAAC [3], [14]; los enlaces también usan /64 por uniformidad y los loopbacks /128.

**¿Por qué IPv6 solo en intranets y DMZ?** Lo pide el enunciado: la empresa ya migró a IPv6 y el proveedor sigue en IPv4. Eso obliga a un mecanismo de transición (túnel 6in4, ver [Túnel IPv6 sobre IPv4 y VPN IPsec](Túnel-IPv6-sobre-IPv4-y-VPN-IPsec)).

## Espacios asignados (X = 6)

| Bloque | Fórmula del enunciado | Espacio |
| --- | --- | --- |
| INTERNET (IPv4) | 86.106.76+X.0/24 | 86.106.82.0/24 |
| Intranet BOG | 2001:1200:EA1X::/48 | 2001:1200:EA16::/48 |
| DMZ y enlace ISP_BOG | 2001:1200:EC1X::/48 | 2001:1200:EC16::/48 |
| Loopbacks y túnel | 2001:1200:ED1X::/48 | 2001:1200:ED16::/48 |
| Intranet MAD | 2001:1200:EB2X::/48 | 2001:1200:EB26::/48 |
| Enlace ISP_ESP | 2001:1200:ED2X::/48 | 2001:1200:ED26::/48 |

## Subneteo IPv4 – INTERNET

El /24 se divide en /30 (máscara 255.255.255.252, bloques de 4 direcciones). Se usan los 5 primeros; quedan 59 libres para crecer.

| Enlace | Red | Extremo A | Extremo B | Broadcast | Protocolo |
| --- | --- | --- | --- | --- | --- |
| ISP_BOG – ISP_NET | 86.106.82.0/30 | .1 (ISP_BOG Se0/2/1) | .2 (ISP_NET Se0/2/0) | .3 | EIGRP 100 |
| ISP_NET – ISP_ESP | 86.106.82.4/30 | .5 (ISP_NET Se0/2/1) | .6 (ISP_ESP Se0/2/1) | .7 | EIGRP 100 |
| ISP_BOG – ISP_FL | 86.106.82.8/30 | .9 (ISP_BOG Se0/3/0) | .10 (ISP_FL Se0/2/0) | .11 | OSPFv2 área 0 |
| ISP_FL – ISP_ESP | 86.106.82.12/30 | .13 (ISP_FL Se0/3/0) | .14 (ISP_ESP Se0/3/0) | .15 | OSPFv2 área 0 |
| ISP_NET – ISP_FL | 86.106.82.16/30 | .17 (ISP_NET Se0/3/0) | .18 (ISP_FL Se0/2/1) | .19 | OSPFv2 área 0 |

## Subneteo IPv6

| Red | Prefijo | Gateway / extremos |
| --- | --- | --- |
| BOG VLAN 10 – Invitados | 2001:1200:EA16:10::/64 | R1_BOG Fa0/1.10 ::1 |
| BOG VLAN 20 – Empleados | 2001:1200:EA16:20::/64 | R1_BOG Fa0/1.20 ::1 |
| BOG VLAN 30 – Servidores e impresoras | 2001:1200:EA16:30::/64 | R1_BOG Fa0/1.30 ::1 |
| BOG VLAN 99 – Nativa y gestión | 2001:1200:EA16:99::/64 | R1_BOG Fa0/1.99 ::1 |
| DMZ | 2001:1200:EC16:1::/64 | R1_BOG Fa0/0 ::1 |
| R1_BOG – ISP_BOG | 2001:1200:EC16:2::/64 | R1 ::1 / ISP_BOG ::2 |
| Túnel 6in4 ISP_BOG – ISP_ESP | 2001:1200:ED16:FF::/64 | ISP_BOG ::1 / ISP_ESP ::2 |
| ISP_ESP – R2_ESP | 2001:1200:ED26:1::/64 | ISP_ESP ::1 / R2 ::2 |
| R2_ESP – MLSW_MAD | 2001:1200:EB26:1::/64 | R2 ::1 / MLSW ::2 |
| MAD VLAN 10 – Invitados | 2001:1200:EB26:10::/64 | MLSW SVI ::1 |
| MAD VLAN 20 – Empleados | 2001:1200:EB26:20::/64 | MLSW SVI ::1 |
| MAD VLAN 30 – Servidores e impresoras | 2001:1200:EB26:30::/64 | MLSW SVI ::1 |
| MAD VLAN 99 – Nativa y gestión | 2001:1200:EB26:99::/64 | MLSW SVI ::1 |

Todas las interfaces de gateway usan además el link-local fijo `FE80::1`, así los hosts siempre ven el mismo gateway.

## Tabla de direccionamiento por equipo

| Equipo | Interfaz | Dirección | Notas |
| --- | --- | --- | --- |
| R1_BOG | Fa0/0 | 2001:1200:EC16:1::1/64 | DMZ |
| R1_BOG | Fa0/1.10 / .20 / .30 / .99 | 2001:1200:EA16:{10,20,30,99}::1/64 | Router-on-a-stick |
| R1_BOG | Se0/2/0 | 2001:1200:EC16:2::1/64 | Hacia ISP_BOG |
| R1_BOG | Loopback0 | 2001:1200:ED16:1::1/128 | OSPFv3 router-id 1.1.1.1 |
| ISP_BOG | Se0/2/0 | 2001:1200:EC16:2::2/64 | Hacia R1_BOG |
| ISP_BOG | Se0/2/1 / Se0/3/0 | 86.106.82.1/30 / 86.106.82.9/30 | INTERNET |
| ISP_BOG | Tunnel0 | 2001:1200:ED16:FF::1/64 | Origen Se0/2/1, destino 86.106.82.6 |
| ISP_BOG | Loopback1 | 2001:1200:ED16:2::1/128 | Router-id 2.2.2.2 |
| ISP_NET | Se0/2/0 / Se0/2/1 / Se0/3/0 | 86.106.82.2 / .5 / .17 (/30) | Router-id 3.3.3.3 |
| ISP_FL | Se0/2/0 / Se0/2/1 / Se0/3/0 | 86.106.82.10 / .18 / .13 (/30) | Router-id 4.4.4.4 |
| ISP_ESP | Se0/2/1 / Se0/3/0 | 86.106.82.6/30 / 86.106.82.14/30 | INTERNET |
| ISP_ESP | Se0/2/0 | 2001:1200:ED26:1::1/64 | Hacia R2_ESP |
| ISP_ESP | Tunnel0 | 2001:1200:ED16:FF::2/64 | Origen Se0/2/1, destino 86.106.82.1 |
| ISP_ESP | Loopback1 | 2001:1200:ED16:3::1/128 | Router-id 5.5.5.5 |
| R2_ESP | Se0/2/0 | 2001:1200:ED26:1::2/64 | Hacia ISP_ESP |
| R2_ESP | Fa0/0 | 2001:1200:EB26:1::1/64 | Hacia MLSW_MAD |
| R2_ESP | Loopback0 | 2001:1200:ED16:4::1/128 | Router-id 6.6.6.6 |
| MLSW_MAD | Fa0/1 (puerto enrutado) | 2001:1200:EB26:1::2/64 | Router-id 7.7.7.7 |
| MLSW_MAD | Vlan10 / 20 / 30 / 99 | 2001:1200:EB26:{10,20,30,99}::1/64 | SVI |
| SW1 / SW2 / SW3 | Vlan99 | 2001:1200:EA16:99::11 / ::12 / ::13 | Gestión SNMP |
| SW4 / SW5 | Vlan99 | 2001:1200:EB26:99::11 / ::12 | Gestión SNMP |
| Web_Server | Fa0 | 2001:1200:EC16:1::10 | www.ecd.net |
| DNS_Server | Fa0 | 2001:1200:EC16:1::20 | dns.ecd.net |
| Tracker_Server | Fa0 | 2001:1200:EC16:1::30 | tracker.ecd.net |
| DHCP_Server | Fa0 | 2001:1200:EA16:30::10 | VLAN 30 |
| Printer0 / Printer1 | Fa0 | 2001:1200:EA16:30::20 / ::21 | Estáticas |
| Printer2 / Printer3 | Fa0 | 2001:1200:EB26:30::20 / ::21 | Estáticas |
| PC1, PC3 (BOG invitados) | Fa0 | DHCPv6 en 2001:1200:EA16:10::/64 | Stateful |
| PC2, PC4 (BOG empleados) | Fa0 | DHCPv6 en 2001:1200:EA16:20::/64 | Stateful |
| PC5, PC8 (MAD invitados) | Fa0 | SLAAC en 2001:1200:EB26:10::/64 | EUI-64 |
| PC6, PC7 (MAD empleados) | Fa0 | SLAAC en 2001:1200:EB26:20::/64 | EUI-64 |

## Evidencias

Interfaces IPv6 de R1_BOG (`show ip interface brief` y `show ipv6 interface brief`):

![Interfaces R1_BOG](images/r1bog_interfaces.png)

Interfaces IPv6 del MLSW_MAD (puerto enrutado hacia R2 y SVI de las VLAN):

![MLSW IPv6 1](images/mlsw_ipv6_brief_1.png)
![MLSW IPv6 2](images/mlsw_ipv6_brief_2.png)
