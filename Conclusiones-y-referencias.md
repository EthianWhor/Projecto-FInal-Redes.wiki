# Conclusiones y referencias

## Conclusiones

1. Un plan de direccionamiento donde el ID de subred coincide con el de la VLAN (por ejemplo 2001:1200:EA16:**20**::/64 para la VLAN 20) facilita leer, filtrar y depurar la red: las ACL y las pruebas se escribieron directamente sobre esos prefijos.
2. La tunelización 6in4 permite que dos islas IPv6 se comuniquen sobre un proveedor solo IPv4 sin tocar su red [5]; sumada a IPsec [6], [7], el tráfico entre sedes viaja cifrado y autenticado, como lo muestran los contadores de la SA.
3. Correr OSPFv3 sobre el túnel hace que las dos sedes se comporten como un solo dominio de enrutamiento IPv6, y la redistribución mutua une los dominios EIGRP y OSPF del INTERNET.
4. Ubicar las ACL extendidas en la entrada de cada VLAN de usuarios descarta el tráfico prohibido lo más cerca del origen, antes de consumir la WAN.
5. La elección del método de asignación depende del equipo y de la necesidad de control: DHCPv6 stateful da trazabilidad (Bogotá) y SLAAC no requiere servidor (Madrid).
6. Las aplicaciones sobre sockets TCP deben prever reconexiones: sin ellas, una caída corta en la WAN detiene el sistema de seguimiento.

## Recomendaciones

- En equipos reales, usar `ipv6 dhcp relay destination` para centralizar DHCPv6 en el DHCP_Server de la VLAN 30.
- Separar la VLAN de gestión de la VLAN nativa.
- Usar SNMPv3 con autenticación y cifrado en lugar de comunidades en texto plano.
- Cambiar la clave precompartida de IPsec por certificados y usar un grupo Diffie-Hellman más fuerte (14 o superior).
- Agregar un enlace de respaldo o un segundo túnel para que una caída de ISP_BOG o ISP_ESP no corte la comunicación entre sedes.

## Referencias

[1] S. Deering and R. Hinden, "Internet Protocol, Version 6 (IPv6) Specification," IETF, RFC 8200, Jul. 2017.

[2] T. Narten, E. Nordmark, W. Simpson, and H. Soliman, "Neighbor Discovery for IP version 6 (IPv6)," IETF, RFC 4861, Sep. 2007.

[3] S. Thomson, T. Narten, and T. Jinmei, "IPv6 Stateless Address Autoconfiguration," IETF, RFC 4862, Sep. 2007.

[4] T. Mrugalski, M. Siodelski, B. Volz, A. Yourtchenko, M. Richardson, S. Jiang, T. Lemon, and T. Winters, "Dynamic Host Configuration Protocol for IPv6 (DHCPv6)," IETF, RFC 8415, Nov. 2018.

[5] E. Nordmark and R. Gilligan, "Basic Transition Mechanisms for IPv6 Hosts and Routers," IETF, RFC 4213, Oct. 2005.

[6] S. Kent and K. Seo, "Security Architecture for the Internet Protocol," IETF, RFC 4301, Dec. 2005.

[7] S. Kent, "IP Encapsulating Security Payload (ESP)," IETF, RFC 4303, Dec. 2005.

[8] D. Harrington, R. Presuhn, and B. Wijnen, "An Architecture for Describing Simple Network Management Protocol (SNMP) Management Frameworks," IETF, RFC 3411, Dec. 2002.

[9] R. Coltun, D. Ferguson, J. Moy, and A. Lindem, "OSPF for IPv6," IETF, RFC 5340, Jul. 2008.

[10] J. Moy, "OSPF Version 2," IETF, RFC 2328, Apr. 1998.

[11] D. Savage, J. Ng, S. Moore, D. Slice, P. Paluch, and R. White, "Cisco's Enhanced Interior Gateway Routing Protocol (EIGRP)," IETF, RFC 7868, May 2016.

[12] *IEEE Standard for Local and Metropolitan Area Networks—Bridges and Bridged Networks*, IEEE Std 802.1Q-2018, 2018.

[13] W. Eddy, Ed., "Transmission Control Protocol (TCP)," IETF, RFC 9293, Aug. 2022.

[14] R. Hinden and S. Deering, "IP Version 6 Addressing Architecture," IETF, RFC 4291, Feb. 2006.

[15] Cisco Networking Academy, "Cisco Packet Tracer," versión 9.0.1. [Software]. Disponible: https://www.netacad.com/cisco-packet-tracer
