# Verificación y resultados

Los 10 puntos del procedimiento se probaron en Packet Tracer y todos dieron el resultado esperado. La tabla resume cada prueba y enlaza a la página con su evidencia.

| # | Requerimiento | Prueba | Resultado | Evidencia |
| --- | --- | --- | --- | --- |
| 1 | Direccionamiento | `show ipv6 interface brief` en R1_BOG y MLSW_MAD | Interfaces arriba con las direcciones del plan | [Diseño y direccionamiento](Diseño-y-direccionamiento) |
| 2 | Topología | Equipos y enlaces de la Figura 1 | 2811, 2960 y 3560 montados y enlazados | [Topología y configuración](Topología-y-configuración) |
| 3 | Asignación | IP Configuration de PC1–PC8; `show ipv6 dhcp pool` | BOG por DHCPv6 stateful, MAD por SLAAC (EUI-64) | [Servicios de red](Servicios-de-red) |
| 4 | ACL web | Navegador de PC1, PC2, PC5 y PC6 a http/https://www.ecd.net | Los 4 casos cumplen la política (tabla abajo) | [Servicios de red](Servicios-de-red) |
| 4 | DNS | `ping www.ecd.net` y navegador | Resuelve a 2001:1200:EC16:1::10 | [Servicios de red](Servicios-de-red) |
| 5 | VLAN y troncales | `show vlan brief`, `show interfaces trunk` | 802.1Q, nativa 99, VLAN 10/20/30/99 permitidas | [Topología y configuración](Topología-y-configuración) |
| 5 | Enrutamiento | `show ip route` (ISP_BOG), `show ipv6 route` (R1_BOG) | Rutas EIGRP, OSPF y OSPFv3 hacia Madrid | [Topología y configuración](Topología-y-configuración) |
| 6 | Túnel + IPsec | `show interfaces tunnel 0`, `show crypto isakmp sa`, `show crypto ipsec sa`, ping BOG → MAD | Túnel arriba, SA activa, contadores encaps/decaps creciendo, 4/4 respuestas | [Túnel IPv6 sobre IPv4 y VPN IPsec](Túnel-IPv6-sobre-IPv4-y-VPN-IPsec) |
| 7 | SNMP | MIB Browser get/set desde empleados e invitados de ambas sedes | Solo VLAN 20 de cada sede gestiona su intranet | [Gestión SNMP](Gestión-SNMP) |
| 8 | Servicios adicionales | DNS, gestión VLAN 99, vista web Tracker | Funcionando | [Servicios de red](Servicios-de-red) |
| 9 | Employee Tracker | Salida de los 3 programas y navegador de PC7 | Posiciones cada segundo, ACK, alertas de vuelta al Relay | [Employee Tracker](Employee-Tracker) |
| 10 | Configuraciones | Exportar running-config | 13 archivos `.txt` | Entregados en Teams |

## Política de acceso web

| PC | Usuario | http://www.ecd.net | https://www.ecd.net |
| --- | --- | --- | --- |
| PC1 | BOG invitado | Carga | Request Timeout |
| PC2 | BOG empleado | Request Timeout | Carga |
| PC5 | MAD invitado | Carga | Request Timeout |
| PC6 | MAD empleado | Request Timeout | Carga |

## Análisis

- **Capa de red:** las rutas O de OSPFv3 hacia 2001:1200:EB26::/48 en R1_BOG muestran que el túnel funciona como un enlace más: OSPFv3 forma vecindad sobre Tunnel0 y propaga las redes de cada sede.
- **Seguridad:** el contador #pkts encaps (3620) y decaps (3305) de la SA IPsec subió con el tráfico entre sedes, lo que confirma que ese tráfico viaja cifrado por INTERNET.
- **Filtrado:** el tráfico prohibido (HTTPS de invitados, HTTP de empleados, SNMP fuera de la VLAN 20) se descarta en la primera interfaz del router o MLSW y no consume ancho de banda de la WAN.
- **Latencia:** el ping Bogotá–Madrid tuvo un promedio de 23 ms con TTL 123 (5 saltos desde 128), consistente con el camino R1 → ISP_BOG → túnel → ISP_ESP → R2 → MLSW.
