# Gestión SNMP (punto 7)

Cada intranet se gestiona por SNMP: los agentes están en su router o MLSW y en sus switches, y solo los PCs de empleados (VLAN 20) de esa misma sede pueden hacer `get` y `set`. Invitados, servidores y la otra sede quedan bloqueados por ACL.

## Agentes y comunidades

| Sede | Equipo gestionado | Dirección de gestión |
| --- | --- | --- |
| Bogotá | R1_BOG | 2001:1200:EA16:20::1 (o cualquier interfaz) |
| Bogotá | SW1 / SW2 / SW3 | 2001:1200:EA16:99::11 / ::12 / ::13 |
| Madrid | MLSW_MAD | 2001:1200:EB26:20::1 (o cualquier SVI) |
| Madrid | SW4 / SW5 | 2001:1200:EB26:99::11 / ::12 |

```
snmp-server community ECDro RO
snmp-server community ECDrw RW
```

`ECDro` permite leer (get) y `ECDrw` leer y escribir (set). En los 2960 se activó IPv6 para la gestión:

```
sdm prefer dual-ipv4-and-ipv6 default   ! requiere reload
interface Vlan99
 ipv6 address 2001:1200:EA16:99::11/64
ipv6 route ::/0 2001:1200:EA16:99::1
```

## ¿Qué servicio se configura para negar SNMP a las demás VLAN?

ACL IPv6 extendidas sobre **UDP 161**, el puerto del agente SNMP [8]. En Packet Tracer `snmp-server community` no acepta una ACL como argumento, así que el filtro va en las interfaces:

| ACL | Dónde | Regla SNMP |
| --- | --- | --- |
| BOG-IN | Entrada de Fa0/1.10, .20 y .30 de R1_BOG | Permite UDP 161 solo desde 2001:1200:EA16:20::/64; niega el resto |
| MAD-IN | Entrada de Vlan10, 20 y 30 del MLSW_MAD | Permite UDP 161 solo desde 2001:1200:EB26:20::/64; niega el resto |
| WAN-SNMP | Entrada de Se0/2/0 de R1_BOG y Fa0/1 del MLSW_MAD | Niega UDP 161 que llega desde la WAN, para que una sede no gestione a la otra |

```
ipv6 access-list WAN-SNMP
 deny udp any any eq 161
 permit ipv6 any any
```

## Pruebas get y set (MIB Browser)

| Prueba | Origen | Destino | OID | Resultado |
| --- | --- | --- | --- | --- |
| Get | PC2 (BOG empleado) | SW1 | sysName (.1.3.6.1.2.1.1.5.0) | SW1_Intranet |
| Get | PC1 (BOG invitado) | SW1 | sysLocation (.1.3.6.1.2.1.1.6.0) | Timeout (bloqueado) |
| Get | PC6 (MAD empleado) | SW4 | sysName | SW4_Intranet |
| Set | PC6 (MAD empleado) | SW4 | sysLocation (.1.3.6.1.2.1.1.6.0) | "Madrid-Rack1" aceptado |
| Get | PC8 (MAD invitado) | SW1 (otra sede) | sysName | Timeout (bloqueado) |

![Get PC2 a SW1](images/snmp_pc2_get_sysname.png)
![Timeout PC1](images/snmp_pc1_timeout.png)
![Get PC6 a SW4](images/snmp_pc6_get_sysname.png)
![Set PC6 a SW4](images/snmp_pc6_set_syslocation.png)
![Timeout PC8](images/snmp_pc8_timeout.png)

> _Pendiente: captura del **set** desde PC2 sobre un equipo de Bogotá (por ejemplo sysContact en SW1) mostrando el valor escrito._

## Análisis del flujo SNMP en modo simulación (Resultados y Análisis, punto 4)

El intercambio SNMP sigue un esquema solicitud–respuesta sobre UDP:

1. **GetRequest:** el gestor (MIB Browser de PC2) arma un mensaje SNMP con la comunidad de lectura `ECDro` y el OID pedido, y lo envía al puerto UDP 161 del agente.
2. El paquete entra a R1_BOG por Fa0/1.20; `BOG-IN` lo permite porque viene de la VLAN 20, y R1 lo enruta hacia la VLAN 99 del switch.
3. **GetResponse:** el agente revisa la comunidad, lee el valor del OID y responde al gestor con el valor (por ejemplo `SW1_Intranet`).
4. **SetRequest:** igual que el get, pero con la comunidad de escritura `ECDrw`, el OID y el nuevo valor; el agente lo guarda y contesta con una **GetResponse** que confirma el valor escrito.
5. **Intento bloqueado:** desde PC1 la GetRequest llega a Fa0/1.10, `BOG-IN` la descarta (`deny udp any any eq 161`) y el MIB Browser da timeout.

Detalle de la PDU que sale de PC2 (UDP 161, comunidad `ECDro`, campos PDU Type, Request ID, Error Status, Error Index y Variable Bindings):

![PDU SNMP de PC2](images/snmp_pdu_pc2.png)

> _Pendiente (Camal): capturas del modo simulación con filtro SNMP de la GetResponse que vuelve al PC, del SetRequest y su respuesta, y del paquete descartado en R1_BOG cuando lo envía PC1._
