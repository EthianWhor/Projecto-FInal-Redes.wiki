# Túnel IPv6 sobre IPv4 y VPN IPsec (punto 6)

Las intranets IPv6 se unen a través del INTERNET IPv4 con un túnel manual 6in4 entre ISP_BOG e ISP_ESP, y ese túnel viaja cifrado por una VPN IPsec sitio a sitio. Con esto los usuarios de Madrid llegan al servidor web de la DMZ y las dos sedes se comunican de forma segura.

## ¿Qué mecanismo de migración se necesita?

INTERNET solo enruta IPv4, así que los paquetes IPv6 no pueden cruzarlo tal cual. Se usó **tunelización (transición)**: cada paquete IPv6 se mete dentro de un paquete IPv4 (protocolo 41) en un extremo y se saca en el otro [5].

| Opción | Ventaja | Desventaja | Decisión |
| --- | --- | --- | --- |
| 6in4 manual (`ipv6ip`) | Simple, extremos fijos, soporta OSPFv3 | Hay que configurar ambos extremos | **Elegida** |
| GRE | Lleva multicast y otros protocolos | Más cabecera | No necesaria |
| 6to4 automático | Sin configurar extremos | Usa el prefijo 2002::/16, no el de la empresa | Descartada |
| Doble pila en INTERNET | Sin túnel | INTERNET es del proveedor y debe quedar solo IPv4 | Descartada |

```
interface Tunnel0
 ipv6 address 2001:1200:ED16:FF::1/64
 ipv6 ospf 1 area 0
 tunnel source Serial0/2/1
 tunnel destination 86.106.82.6
 tunnel mode ipv6ip
```

En ISP_ESP la configuración es la espejo: 2001:1200:ED16:FF::2/64 y destino 86.106.82.1. OSPFv3 corre sobre el túnel, así que cada sede aprende las redes de la otra.

## ¿Qué servicios dan la comunicación segura?

El túnel solo encapsula: el contenido viaja legible por INTERNET. Para cifrarlo se configuró una **VPN IPsec sitio a sitio** [6], [7] que protege todo el tráfico entre los extremos del túnel.

| Fase | Parámetro | Valor |
| --- | --- | --- |
| IKE (ISAKMP), fase 1 | Cifrado | AES 256 |
| | Integridad | SHA |
| | Autenticación | Clave precompartida |
| | Diffie-Hellman | Grupo 5 |
| | Vida | 86 400 s |
| IPsec, fase 2 | Transform set | `ECD-TS`: ESP AES 256 + ESP SHA-HMAC |
| | Tráfico protegido | ACL 110: host 86.106.82.1 ↔ host 86.106.82.6 (los extremos del túnel) |
| | Aplicado en | `crypto map ECD-VPN` en Se0/2/1 de ISP_BOG e ISP_ESP |

```
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400
crypto isakmp key ******** address 86.106.82.6
crypto ipsec transform-set ECD-TS esp-aes 256 esp-sha-hmac
access-list 110 permit ip host 86.106.82.1 host 86.106.82.6
crypto map ECD-VPN 10 ipsec-isakmp
 set peer 86.106.82.6
 set transform-set ECD-TS
 match address 110
interface Serial0/2/1
 crypto map ECD-VPN
```

**¿Dónde se configuran?** En los routers que forman el borde entre las dos sedes y el INTERNET IPv4 (ISP_BOG e ISP_ESP). Como la ACL 110 abarca los extremos del túnel, todo lo que pasa por el túnel queda cifrado.

## Evidencias

Tunnel0 arriba en ISP_BOG, con transporte IPv6/IP entre 86.106.82.1 y 86.106.82.6:

![Tunnel0](images/isp_bog_tunnel0.png)

Asociación IKE activa (QM_IDLE, ACTIVE):

![ISAKMP SA](images/isp_bog_isakmp_sa.png)

Asociación IPsec con contadores de paquetes cifrados y descifrados (#pkts encaps/decaps):

![IPsec SA](images/isp_bog_ipsec_sa.png)

Ping de Bogotá a PC5 en Madrid (2001:1200:EB26:10:202:16FF:FEC0:743): 4 de 4 respuestas, cruzando el túnel cifrado:

![Ping BOG-MAD](images/ping_bog_mad.png)
