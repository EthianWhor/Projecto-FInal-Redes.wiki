# Servicios de red

Bogotá asigna direcciones con DHCPv6 stateful desde R1_BOG, Madrid con SLAAC desde el MLSW, y servidores, impresoras e infraestructura usan direcciones estáticas. El DNS resuelve el dominio `ecd.net` y unas ACL IPv6 controlan cómo entra cada tipo de usuario a la página web.

## Asignación de direcciones (punto 3)

**¿Qué métodos se deben configurar y en qué equipos?**

| Zona | Método | Dónde se configura | Por qué |
| --- | --- | --- | --- |
| BOG VLAN 10 y 20 | DHCPv6 **stateful** (M=1, O=1) | Servidor DHCPv6 en R1_BOG | Deja registro de qué dirección tiene cada equipo (útil para auditar ACL y SNMP) y entrega DNS y dominio |
| MAD VLAN 10 y 20 | **SLAAC** (EUI-64) | RA de las SVI del MLSW_MAD | El 3560 de Packet Tracer no tiene servidor DHCPv6 |
| VLAN 30, DMZ, enlaces | Estática | Cada equipo | Los servidores e impresoras necesitan una dirección fija que no cambie |

### Comparación de métodos

| Método | Quién asigna la dirección | Quién da el DNS | Registro de asignaciones |
| --- | --- | --- | --- |
| SLAAC | El propio host (prefijo del RA + identificador) | No (sin RDNSS) | No |
| DHCPv6 stateless | El host (SLAAC) | Servidor DHCPv6 | No |
| DHCPv6 stateful | Servidor DHCPv6 | Servidor DHCPv6 | Sí |

### Bogotá: DHCPv6 stateful

```
ipv6 dhcp pool BOG_GUEST
 address prefix 2001:1200:EA16:10::/64
 dns-server 2001:1200:EC16:1::20
 domain-name ecd.net
ipv6 dhcp pool BOG_INTERNAL
 address prefix 2001:1200:EA16:20::/64
 dns-server 2001:1200:EC16:1::20
 domain-name ecd.net
interface FastEthernet0/1.10
 ipv6 nd managed-config-flag
 ipv6 nd other-config-flag
 ipv6 dhcp server BOG_GUEST
```

Con M=1 el RA le dice al host que pida la dirección por DHCPv6 [4]; el gateway (FE80::1) llega por el RA [2]. `show ipv6 interface fa0/1.10` confirma "Hosts use DHCP to obtain routable addresses".

**¿Por qué no lo entrega el DHCP_Server?** Se probó y no funciona en Packet Tracer: el 2811 no tiene `ipv6 dhcp relay destination` (`ipv6 dhcp ?` solo ofrece `client` y `server`), y al darle al DHCP_Server una tarjeta en cada VLAN, Packet Tracer puso como gateway del PC el link-local del servidor y el PC perdió conectividad. Ver [Retos y soluciones](Retos-y-soluciones). En equipos reales bastaría `ipv6 dhcp relay destination 2001:1200:EA16:30::10` en cada subinterfaz.

### Madrid: SLAAC

Las SVI anuncian el prefijo /64 sin flags M ni O y cada PC arma su dirección con EUI-64 [3]: por ejemplo PC5, con MAC 0002.16C0.0743, queda en 2001:1200:EB26:10:202:16FF:FEC0:743. `show ipv6 interface vlan 10` confirma "Hosts use stateless autoconfig for addresses". El DNS se configura en el host.

### Evidencias

Pools DHCPv6 en R1_BOG:

![Pools DHCPv6](images/r1bog_dhcp_pool.png)

PCs de Bogotá (DHCPv6, direcciones del pool, DNS 2001:1200:EC16:1::20):

![PC1](images/pc1_ipv6.png)
![PC2](images/pc2_ipv6.png)
![PC3](images/pc3_ipv6.png)
![PC4](images/pc4_ipv6.png)

PCs de Madrid (SLAAC, identificador EUI-64 con FF:FE en el medio):

![PC5](images/pc5_ipv6.png)
![PC6](images/pc6_ipv6.png)
![PC7](images/pc7_ipv6.png)
![PC8](images/pc8_ipv6.png)

## DNS (punto 4)

El DNS_Server (2001:1200:EC16:1::20) gestiona el dominio `ecd.net`, formado con las iniciales de los integrantes.

| Nombre | Tipo | Dirección |
| --- | --- | --- |
| ecd.net | AAAA | 2001:1200:EC16:1::10 |
| www.ecd.net | AAAA | 2001:1200:EC16:1::10 |
| tracker.ecd.net | AAAA | 2001:1200:EC16:1::30 |
| dns.ecd.net | AAAA | 2001:1200:EC16:1::20 |

## Servidor web (punto 4)

El Web_Server publica una página personalizada ("ECD Corp – ecd.net") por HTTP (80) y HTTPS (443).

![Página web por HTTPS desde PC7](images/pc7_https.png)

## ACL de acceso web (punto 4)

**¿Qué servicio se debe configurar?** Listas de control de acceso (ACL) IPv6 extendidas, que filtran por origen, destino y puerto.

**Política pedida:**

| Usuarios | HTTP (80) | HTTPS (443) |
| --- | --- | --- |
| BOG invitados (VLAN 10) | Permitido | Bloqueado |
| BOG empleados (VLAN 20) | Bloqueado | Permitido |
| MAD invitados (VLAN 10) | Permitido | Bloqueado |
| MAD empleados (VLAN 20) | Bloqueado | Permitido |

**¿Dónde se ubican?** Como ACL extendidas, lo más cerca posible del origen: en la entrada de cada VLAN de usuarios. Así el tráfico prohibido se descarta antes de cruzar la WAN o el túnel.

```
ipv6 access-list BOG-IN
 deny tcp 2001:1200:EA16:10::/64 host 2001:1200:EC16:1::10 eq 443
 deny tcp 2001:1200:EA16:20::/64 host 2001:1200:EC16:1::10 eq 80
 permit udp 2001:1200:EA16:20::/64 any eq 161
 deny udp any any eq 161
 permit ipv6 any any
interface FastEthernet0/1.10
 ipv6 traffic-filter BOG-IN in
```

`BOG-IN` se aplica en Fa0/1.10, .20 y .30 de R1_BOG. En Madrid, `MAD-IN` tiene las mismas reglas con los prefijos 2001:1200:EB26:10::/64 y 2001:1200:EB26:20::/64 y se aplica en la entrada de Vlan10, Vlan20 y Vlan30 del MLSW. Las líneas de UDP 161 son de SNMP (ver [Gestión SNMP](Gestión-SNMP)).

## Servicios adicionales (punto 8)

| Servicio | Justificación |
| --- | --- |
| DNS con registros AAAA | Permite usar nombres (www.ecd.net, tracker.ecd.net) en vez de direcciones IPv6 de 128 bits |
| VLAN 99 de gestión IPv6 en los switches | Los 2960 necesitan una dirección IPv6 (`sdm prefer dual-ipv4-and-ipv6 default`, SVI Vlan99 y ruta `::/0`) para ser gestionados por SNMP |
| ACL `WAN-SNMP` | Impide que una sede gestione la otra por SNMP |
| Vista web del Employee Tracker (HTTP en Tracker_Server) | Monitoreo desde el navegador de PC7, sin abrir la consola del Dashboard |
| Endurecimiento básico | Contraseñas cifradas, banner y puertos sin uso apagados |
