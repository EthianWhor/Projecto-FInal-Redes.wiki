# Retos y soluciones

La mayoría de los problemas vinieron de diferencias entre Packet Tracer y el IOS real. Cada reto se clasifica por la capa TCP/IP donde ocurrió, con su causa, cómo se diagnosticó y cómo se resolvió.

| # | Reto | Capa TCP/IP | Solución |
| --- | --- | --- | --- |
| 1 | El MLSW 3650 no enrutaba IPv6 de tránsito | Internet (red) | Cambio al 3560-24PS de la Figura 1 con `sdm prefer dual-ipv4-and-ipv6 routing` |
| 2 | Sin relay DHCPv6 y el PC toma al servidor DHCPv6 como gateway | Aplicación / Internet | DHCPv6 stateful en R1_BOG |
| 3 | El 3560 no tiene servidor DHCPv6 | Aplicación | SLAAC en Madrid |
| 4 | `snmp-server community` no acepta ACL | Aplicación / Transporte | ACL IPv6 de interfaz sobre UDP 161 |
| 5 | Los 2960 no tenían IPv6 de gestión | Internet | `sdm prefer dual-ipv4-and-ipv6 default`, SVI en VLAN 99 y ruta `::/0` |
| 6 | PCs de BOG con solo link-local tras fijar el gateway a mano | Internet | Interfaz en Automatic; gateway por RA |
| 7 | Los PCs no pueden correr un servidor HTTP en Programming | Aplicación | La vista web la sirve el Tracker_Server |
| 8 | La vista web no cargaba desde Madrid | Internet / Acceso a la red | Página reducida a menos de 1 KB |
| 9 | Los scripts se caían al reutilizar un TCPClient cerrado | Transporte / Aplicación | Nuevo TCPClient en cada reconexión; try/except en el Relay |
| 10 | Adyacencias y enlaces seriales que caen tras muchas horas de simulación | Acceso a la red / Internet | Se recuperan solos; reabrir el archivo antes de demostrar |

## Detalle

**1. MLSW 3650 sin enrutamiento IPv6 de tránsito.** Los PCs de Madrid llegaban a su SVI pero no más allá. Con `show ipv6 route` el MLSW sí tenía las rutas, así que el problema era el reenvío del modelo en Packet Tracer. Se reemplazó por el 3560-24PS, el que dibuja la Figura 1, se aplicó la plantilla SDM dual y se reinició.

**2. DHCP_Server de la Figura 1.** La idea era que el DHCP_Server de la VLAN 30 entregara las direcciones a las VLAN 10 y 20 mediante relay. En el 2811 de Packet Tracer `ipv6 dhcp ?` solo ofrece `client` y `server`. Como alternativa se le dio al servidor una tarjeta en cada VLAN: los PCs recibieron dirección y DNS, pero Packet Tracer les puso como gateway el link-local del servidor (FE80::20A:F3FF:FE75:EA1B) y el ping al servidor web dio 0 de 3. Con stateless pasó lo mismo. Se dejó el servicio en R1_BOG, que es a la vez gateway y servidor.

**3. Sin DHCPv6 en el 3560.** El comando `ipv6 dhcp server` no existe en ese modelo de Packet Tracer. Madrid usa SLAAC, que además no necesita servidor.

**4. SNMP sin ACL en la comunidad.** En IOS real se escribe `snmp-server community ECDro RO <acl>`. Packet Tracer no acepta el último argumento, así que el filtro se hizo en la capa de transporte (UDP 161) con las ACL de interfaz `BOG-IN`, `MAD-IN` y `WAN-SNMP`.

**5. Switches 2960 sin IPv6.** Con la plantilla SDM por defecto la SVI no acepta `ipv6 address`. Se cambió a `dual-ipv4-and-ipv6 default`, se guardó y se reinició cada switch. Como el switch no es router, se le dio una ruta por defecto estática hacia el gateway de la VLAN 99.

**6. PCs solo con link-local.** Al poner el gateway estático en la configuración global, Packet Tracer borraba la dirección global del PC y los pings salían con el link-local. Con la interfaz en Automatic el PC toma dirección por DHCPv6 y gateway por el RA.

**7. Servidor HTTP en un PC.** La clase `HTTPServer` de Programming solo funciona en servidores. La vista web del bonus se movió al Tracker_Server, que ya recibía los datos.

**8. Página del Tracker desde Madrid.** Desde el propio servidor cargaba, pero desde PC7 daba Request Timeout. La sospecha es el tamaño de los paquetes al sumar las cabeceras del túnel 6in4 e IPsec. La página se redujo a menos de 1 KB y cargó desde PC7.

**9. Error "IPC Call ERROR: object does not exist or already deleted".** Al cerrar un `TCPClient` y volver a usarlo, Packet Tracer destruía el objeto. Ahora cada reconexión crea un cliente nuevo y el Relay atrapa el error si un Dashboard se desconecta.

**10. Inestabilidad tras horas de simulación.** Con el archivo abierto muchas horas, algunas vecindades OSPFv3 y líneas seriales cayeron y volvieron solas. No se reprodujo con el archivo recién abierto.
