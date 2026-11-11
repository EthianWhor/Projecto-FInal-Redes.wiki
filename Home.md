# Proyecto Final – Redes y Comunicación de Datos 2026-2

**Diseño e implementación de una red empresarial** · Universidad de La Sabana · Grupo 6 · Dominio `ecd.net`

| Integrante | Rol |
| --- | --- |
| Ethian White | Líder técnico: diseño, direccionamiento y configuración de la red |
| Camal Redondo | Seguridad y gestión: ACL y SNMP |
| David Gualteros | Aplicación y documentación: Employee Tracker y evidencias |

## Resumen

Se diseñó y simuló en Cisco Packet Tracer 9.0.1 la red de una empresa con dos sedes, **Bogotá (BOG)** y **Madrid (MAD)**, unidas a través de un INTERNET que solo funciona en IPv4. Las intranets y la DMZ (servidores Web, DNS y Tracker) funcionan solo en IPv6.

La solución incluye:

- Plan de direccionamiento IPv4/IPv6 con X = 6.
- VLAN por tipo de usuario (invitados, empleados, servidores e impresoras) con troncales 802.1Q.
- EIGRP y OSPFv2 con redistribución mutua en INTERNET y OSPFv3 en la parte IPv6.
- Túnel IPv6 sobre IPv4 (6in4) cifrado con una VPN IPsec entre las dos sedes.
- DHCPv6 stateful en Bogotá y SLAAC en Madrid.
- ACL IPv6 que controlan el acceso a la página web por HTTP/HTTPS y el uso de SNMP.
- Gestión SNMP de routers, MLSW y switches desde los PCs de empleados de cada sede.
- La aplicación **Employee Tracker** sobre sockets TCP, con vista web desde el navegador de PC7.

## Páginas

1. [Diseño y direccionamiento](Diseño-y-direccionamiento)
2. [Topología y configuración](Topología-y-configuración)
3. [Servicios de red](Servicios-de-red)
4. [Túnel IPv6 sobre IPv4 y VPN IPsec](Túnel-IPv6-sobre-IPv4-y-VPN-IPsec)
5. [Gestión SNMP](Gestión-SNMP)
6. [Employee Tracker](Employee-Tracker)
7. [Verificación y resultados](Verificación-y-resultados)
8. [Retos y soluciones](Retos-y-soluciones)
9. [Conclusiones y referencias](Conclusiones-y-referencias)
10. [Equipo y actas](Equipo-y-actas)
11. [Uso de IA](Uso-de-IA)

## Entregables

- Video del proyecto: _https://youtu.be/lWzEUZ1DcD4_
- Archivo de Packet Tracer y configuraciones exportadas (`*_running-config.txt`): entregados en MS Teams.
