# Employee Tracker (punto 9)

El Employee Tracker localiza a un empleado dentro del edificio: PC4 en Bogotá detecta por Bluetooth (BLE) el beacon del empleado y envía cada segundo su posición y actividad al Tracker Server de la DMZ, que la reenvía a PC7 en Madrid. PC7 muestra los datos en tiempo real, genera alertas y las devuelve al servidor, que además publica todo en una página web (bonus).

## Arquitectura

| Componente | Equipo | Dirección | Rol en TCP |
| --- | --- | --- | --- |
| Beacon del empleado | Beacon_EMP001 (dispositivo IoT Bluetooth Beacon) | MAC Bluetooth 000A.4174.EA18 | Emite anuncios BLE que PC4 detecta |
| Tracker App | PC4 (BOG, VLAN 20) | DHCPv6 en 2001:1200:EA16:20::/64 | Cliente hacia el puerto 5000 del Relay |
| Tracker Relay | Tracker_Server (DMZ) | 2001:1200:EC16:1::30 | Servidor en 5000 (App) y 6000 (Dashboard); HTTP en 80 |
| Tracker Dashboard | PC7 (MAD, VLAN 20) | SLAAC en 2001:1200:EB26:20::/64 | Cliente hacia el puerto 6000 del Relay |

```
PC4 Tracker App  --TCP 5000-->  Tracker_Server (Relay)  --TCP 6000-->  PC7 Tracker Dashboard
       ^  "ACK n"                       |   ^  "ALERTA;texto"                  |
       +--------------------------------+   +----------------------------------+
                                        |
                                 HTTP 80: http://tracker.ecd.net (navegador de PC7)
```

Los tres programas están en Python, en la pestaña **Programming** de Packet Tracer, con los módulos `tcp`, `http`, `bluetooth` y `time`.

## Detección del beacon por Bluetooth

Junto a PC4 hay un dispositivo **Bluetooth Beacon** de Packet Tracer (`Beacon_EMP001`, como el beacon "Employee" de la Figura 1), enlazado por Bluetooth con PC4. La Tracker App activa el Bluetooth del PC (`Bluetooth.init()`), registra un manejador con `Bluetooth.onDeviceDiscover()` y lanza `Bluetooth.discover()` cada 3 s. Cuando aparece un dispositivo con nombre `Beacon_EMP001`, lo marca como "en rango" durante 6 s y cada paquete se envía con la fuente `BLE 000A.4174.EA18`.

La posición X,Y y la actividad siguen siendo simuladas, como pide el enunciado, porque el beacon de Packet Tracer solo anuncia su identificador. Si el beacon deja de detectarse, la App sigue enviando en modo respaldo (`RESPALDO = True`) para no detener la demostración.

En modo simulación, los sobres Bluetooth que salen de PC4 hacia el beacon son el descubrimiento BLE; los sobres TCP hacia el Tracker_Server son los datos del empleado.

## Mensajes

| Mensaje | Sentido | Formato | Ejemplo |
| --- | --- | --- | --- |
| Anuncio BLE | Beacon_EMP001 → PC4 | Bluetooth (nombre y MAC del beacon) | `Beacon_EMP001 (000A.4174.EA18)` |
| Posición | App → Relay → Dashboard | `ID;X;Y;ESTADO;SEQ` | `BEACON-EMP-001;74;81;Alta actividad;95` |
| Confirmación | Relay → App | `ACK n` | `ACK 95` |
| Alerta | Dashboard → Relay | `ALERTA;texto` | `ALERTA;BEACON-EMP-001 lleva 61 s en zona restringida` |

- **X, Y:** posición simulada entre 0 y 100 m.
- **ESTADO:** aleatorio entre "En reposo", "En movimiento" y "Alta actividad".
- **SEQ:** número de secuencia, uno por segundo; el Dashboard lo usa para medir el tiempo en una zona.

## Zonas y alertas

| Zona | Condición |
| --- | --- |
| RESTRINGIDA (Data Center) | X ≥ 70 y Y ≥ 70 |
| Oficinas | X < 50 y Y < 50 |
| Sala de reuniones | X ≥ 50 y Y < 50 |
| Recepción / Pasillo | El resto |

El Dashboard genera dos alertas:
1. **Permanencia:** el empleado lleva más de 60 s seguidos en la zona restringida.
2. **Actividad anormal:** el estado pasa directamente de "En reposo" a "Alta actividad".

Para que la demostración sea repetible, la App sigue un escenario de 150 s: 60 s recorriendo el edificio, 80 s dentro de la zona restringida (así se dispara la alerta de permanencia) y 10 s de salida.

## Robustez

- La App espera un `ACK` por cada paquete; si pasan más de 5 sin respuesta, crea un `TCPClient` nuevo y se reconecta.
- El Dashboard se reconecta si pasan 15 s sin datos.
- El Relay atrapa errores al enviar a un Dashboard desconectado y lo retira de la lista.

## Vista web (bonus)

El Relay sirve en HTTP 80 una página que se refresca cada 2 s con la última posición, la zona, un mapa de 10 × 10 celdas (`#` zona restringida, `E` empleado) y las últimas alertas. Se abre desde el navegador de PC7 en **http://tracker.ecd.net**. La página pesa menos de 1 KB para que cruce el túnel 6in4 con IPsec sin problemas (ver [Retos y soluciones](Retos-y-soluciones)).

Página http://tracker.ecd.net abierta en el navegador de PC7: contadores Rx/Tx, posición y zona de BEACON-EMP-001, mapa de 10 × 10 y alertas de actividad anormal:

![Vista web del Tracker en PC7](images/tracker_web_pc7.png)

## Análisis del flujo bidireccional en modo simulación (Resultados y Análisis, punto 3)

1. PC4 abre una conexión TCP (SYN, SYN-ACK, ACK) con 2001:1200:EC16:1::30, puerto 5000.
2. Cada segundo envía un segmento con `ID;X;Y;ESTADO;SEQ`. Entra a R1_BOG por Fa0/1.20 (`BOG-IN` lo permite) y sale a la DMZ por Fa0/0.
3. El Relay contesta `ACK n` a PC4 y reenvía la línea a PC7 por la conexión del puerto 6000.
4. Ese segmento sale de la DMZ, cruza INTERNET dentro del túnel 6in4 cifrado con IPsec (ISP_BOG → ISP_ESP), y llega a PC7 por R2_ESP y el MLSW.
5. Cuando se cumple una condición de alerta, PC7 envía `ALERTA;texto` al Relay por la misma conexión, en sentido contrario: así el flujo es bidireccional.

Segmento TCP que sale de PC4 hacia Tracker_Server (2001:1200:EC16:1::30), puerto origen 1028 y destino 5000, con 61 bytes de datos:

![PC4 hacia Tracker_Server puerto 5000](images/tracker_sim_1_pc4_relay.png)

Segmento TCP que llega a PC7 desde Tracker_Server, puerto origen 6000, tras cruzar el túnel 6in4 con IPsec:

![Tracker_Server hacia PC7 puerto 6000](images/tracker_sim_3_relay_pc7.png)

## Código

<details>
<summary>Tracker App – PC4 (<code>app.py</code>)</summary>

```python
from tcp import *
from bluetooth import *
from time import *
import random

# ============================================================
# Tracker App - PC4 (Intranet BOG, VLAN 20 INTERNAL)
# PF RCD 2026-2 - Grupo 6 (ecd.net)
# 1) Detecta por Bluetooth (BLE) el beacon IoT del empleado
#    (dispositivo "Beacon_EMP001", Beacon Broadcasting activo).
# 2) Por cada beacon detectado genera ID;X;Y;ESTADO;SEQ con la
#    posicion simulada (0-100 m) y un estado de actividad aleatorio.
# 3) Envia el paquete cada segundo al Tracker Relay (DMZ) por TCP/5000.
# ============================================================

RELAY_IP = "2001:1200:EC16:1::30"
RELAY_PORT = 5000
BEACON_NOMBRE = "Beacon_EMP001"   # Display Name del Beacon IoT
BEACON_MAC = ""                    # opcional: MAC del Beacon IoT (Config > Bluetooth)
BEACON_ID = "BEACON-EMP-001"
VIGENCIA = 6        # segundos que se considera "en rango" tras la ultima deteccion
RESPALDO = True     # True: si el beacon no se detecta, sigue enviando posicion simulada
ESTADOS = ["En reposo", "En movimiento", "Alta actividad"]

cli = {"c": None}
st = {"seq": 0, "ack": 0, "x": 20, "y": 20}
ble = {"visto": -99, "mac": ""}

# ---------------- Bluetooth (deteccion del beacon) ----------------
def intentar(nombre, funcion):
    try:
        funcion()
        print("[APP] OK " + nombre)
    except Exception as e:
        print("[APP] FALLA " + nombre + ": " + str(e))

def onDescubierto(mac, nombre):
    esBeacon = (str(nombre) == BEACON_NOMBRE) or (BEACON_MAC != "" and str(mac).upper() == BEACON_MAC.upper())
    if esBeacon:
        if st["seq"] - ble["visto"] > VIGENCIA:
            print("[APP] Beacon detectado por BLE: " + str(nombre) + " (" + str(mac) + ")")
        ble["visto"] = st["seq"]
        ble["mac"] = str(mac)

def iniciarBluetooth():
    intentar("init", lambda: Bluetooth.init())
    intentar("setDiscoverable", lambda: Bluetooth.setDiscoverable(True))
    intentar("onDeviceDiscover", lambda: Bluetooth.onDeviceDiscover(onDescubierto))
    intentar("discover", lambda: Bluetooth.discover())
    print("[APP] Bluetooth listo, buscando beacons...")

# ---------------- TCP hacia el Relay ----------------
def onChange(state):
    print("[APP] Estado TCP con Relay = " + str(state))

def onReceive(data):
    st["ack"] = st["seq"]
    print("[APP] Relay: " + str(data).strip())

def limitar(v, lo, hi):
    if v < lo:
        return lo
    if v > hi:
        return hi
    return v

def simularPosicion():
    # Escenario de 150 s: 60 s recorriendo el edificio, 80 s dentro de la
    # zona restringida (x>=70, y>=70) y 10 s de salida (dispara la alerta de 60 s).
    fase = st["seq"] % 150
    if fase < 60 or fase >= 140:
        st["x"] = limitar(st["x"] + random.randint(-8, 8), 0, 65)
        st["y"] = limitar(st["y"] + random.randint(-8, 8), 0, 65)
    else:
        st["x"] = limitar(st["x"] + random.randint(-3, 6), 72, 100)
        st["y"] = limitar(st["y"] + random.randint(-3, 6), 72, 100)

def conectar():
    print("[APP] Conectando con Tracker Relay [" + RELAY_IP + "]:" + str(RELAY_PORT))
    c = TCPClient()
    c.onConnectionChange(onChange)
    c.onReceive(onReceive)
    c.connect(RELAY_IP, RELAY_PORT)
    cli["c"] = c

def main():
    iniciarBluetooth()
    conectar()
    while True:
        sleep(1)
        if st["seq"] % 3 == 0:
            try:
                Bluetooth.discover()
            except:
                pass
        detectado = (st["seq"] - ble["visto"]) <= VIGENCIA
        simularPosicion()
        actividad = ESTADOS[random.randint(0, 2)]
        st["seq"] += 1
        paquete = BEACON_ID + ";" + str(st["x"]) + ";" + str(st["y"]) + ";" + actividad + ";" + str(st["seq"]) + "\n"
        if detectado or RESPALDO:
            try:
                cli["c"].send(paquete)
            except:
                print("[APP] Error enviando al Relay")
            if detectado:
                fuente = "BLE " + ble["mac"]
            else:
                fuente = "sin deteccion BLE"
            print("[APP] Beacon (" + fuente + ") -> " + paquete.strip())
        else:
            print("[APP] Ningun beacon en rango, no se envia paquete")
        if st["seq"] - st["ack"] > 5:
            print("[APP] Sin ACK del Relay, reconectando...")
            try:
                cli["c"].close()
            except:
                pass
            conectar()
            st["ack"] = st["seq"]

if __name__ == "__main__":
    main()
```

</details>

<details>
<summary>Tracker Relay – Tracker_Server (<code>relay.py</code>)</summary>

```python
from tcp import *
from http import *
from time import *

# ============================================================
# Tracker Relay - Tracker_Server (DMZ, 2001:1200:EC16:1::30)
# PF RCD 2026-2 - Grupo 6 (ecd.net)
# - TCP/5000: recibe los paquetes de la Tracker App (PC4, BOG)
# - TCP/6000: reenvia cada paquete a la Tracker Dashboard (PC7, MAD)
#             y recibe de vuelta las alertas que esta genera
# - HTTP/80 : vista web del Dashboard -> http://tracker.ecd.net
# Formato del paquete: ID;X;Y;ESTADO;SEQ\n
# ============================================================

APP_PORT = 5000
DASH_PORT = 6000

appServer = TCPServer()
dashServer = TCPServer()
dashboards = []
stats = {"rx": 0, "tx": 0}
ultimo = {}
eventos = []
alertas = []

def registrar(lista, texto, maximo):
    lista.insert(0, texto)
    while len(lista) > maximo:
        lista.pop()

def zonaDe(x, y):
    if x >= 70 and y >= 70:
        return "RESTRINGIDA (Data Center)"
    if x < 50 and y < 50:
        return "Oficinas"
    if x >= 50 and y < 50:
        return "Sala de reuniones"
    return "Recepcion / Pasillo"

def onNewDashboard(client):
    print("[RELAY] Dashboard conectada desde " + client.remoteIP())
    dashboards.append(client)
    def onDashChange(state):
        print("[RELAY] Dashboard " + client.remoteIP() + " estado TCP=" + str(state))
    def onDashReceive(data):
        for linea in str(data).split("\n"):
            linea = linea.strip()
            if linea.find("ALERTA;") == 0:
                registrar(alertas, linea[7:], 10)
                print("[RELAY] <- Dashboard ALERTA: " + linea[7:])
            elif len(linea) > 0:
                print("[RELAY] Dashboard dice: " + linea)
    client.onConnectionChange(onDashChange)
    client.onReceive(onDashReceive)

def reenviar(paquete):
    p = paquete.strip().split(";")
    if len(p) >= 5:
        ultimo[p[0]] = p
        registrar(eventos, paquete.strip(), 12)
    if len(dashboards) == 0:
        print("[RELAY] Sin Dashboard conectada, paquete descartado")
        return
    for d in list(dashboards):
        try:
            d.send(paquete)
        except:
            dashboards.remove(d)
            print("[RELAY] Dashboard desconectada, se retira de la lista")
    stats["tx"] += 1
    print("[RELAY] -> Dashboard (#" + str(stats["tx"]) + ") " + paquete.strip())

def onNewApp(client):
    print("[RELAY] Tracker App conectada desde " + client.remoteIP())
    def onAppChange(state):
        print("[RELAY] App " + client.remoteIP() + " estado TCP=" + str(state))
    def onAppReceive(data):
        stats["rx"] += 1
        texto = str(data)
        print("[RELAY] <- App (#" + str(stats["rx"]) + ") " + texto.strip())
        try:
            client.send("ACK " + str(stats["rx"]) + "\n")
        except:
            pass
        for linea in texto.split("\n"):
            if len(linea.strip()) > 0:
                reenviar(linea.strip() + "\n")
    client.onConnectionChange(onAppChange)
    client.onReceive(onAppReceive)

def mapa():
    # Plano 10x10 (celdas de 10 m): '#' zona restringida, '.' libre, 'E' empleado
    h = ""
    fila = 9
    while fila >= 0:
        col = 0
        while col < 10:
            c = "."
            if col >= 7 and fila >= 7:
                c = "#"
            for bid in ultimo:
                p = ultimo[bid]
                if int(int(p[1]) / 10.01) == col and int(int(p[2]) / 10.01) == fila:
                    c = "E"
            h += c + " "
            col += 1
        h += "\n"
        fila -= 1
    return h

def pagina():
    # Pagina compacta (< 1 KB) para que cruce el tunel 6in4 + IPsec sin fragmentar
    h = "<html><head><meta http-equiv='refresh' content='2'></head><body>"
    h += "<h3>Employee Tracker - ecd.net</h3>"
    h += "<p>Rx " + str(stats["rx"]) + " / Tx " + str(stats["tx"]) + "</p>"
    for bid in ultimo:
        p = ultimo[bid]
        h += "<p><b>" + bid + "</b> (" + p[1] + "," + p[2] + ") m - " + zonaDe(int(p[1]), int(p[2])) + " - " + p[3] + " - seq " + p[4] + "</p>"
    h += "<pre>" + mapa() + "</pre>"
    h += "<p><b>Alertas (Dashboard PC7):</b><br>"
    if len(alertas) == 0:
        h += "Sin alertas"
    i = 0
    while i < len(alertas) and i < 3:
        h += "<font color='red'>" + alertas[i] + "</font><br>"
        i += 1
    return h + "</p></body></html>"

def onRouteAll(url, response):
    response.setContentType("text/html")
    response.send(pagina())

def main():
    appServer.onNewClient(onNewApp)
    dashServer.onNewClient(onNewDashboard)
    print("[RELAY] Escuchando Tracker App en TCP/" + str(APP_PORT) + ": " + str(appServer.listen(APP_PORT)))
    print("[RELAY] Escuchando Dashboards en TCP/" + str(DASH_PORT) + ": " + str(dashServer.listen(DASH_PORT)))
    HTTPServer.route("/*", onRouteAll)
    print("[RELAY] Vista web en HTTP/80: " + str(HTTPServer.start(80)))
    while True:
        sleep(3600)

if __name__ == "__main__":
    main()
```

</details>

<details>
<summary>Tracker Dashboard – PC7 (<code>dashboard.py</code>)</summary>

```python
from tcp import *
from time import *

# ============================================================
# Tracker Dashboard - PC7 (Intranet MAD, VLAN 20 INTERNAL)
# PF RCD 2026-2 - Grupo 6 (ecd.net)
# Recibe del Tracker Relay (DMZ) la posicion y actividad de cada
# empleado, genera alertas y las devuelve al Relay (flujo bidireccional),
# que las publica en la vista web http://tracker.ecd.net (Browser de PC7).
# ============================================================

RELAY_IP = "2001:1200:EC16:1::30"
RELAY_PORT = 6000
LIMITE_ZONA = 60

cli = {"c": None}
empleados = {}
eventos = []
alertas = []
st = {"rx": 0, "ciclos": 0, "ultimoRx": 0}

def zonaDe(x, y):
    if x >= 70 and y >= 70:
        return "RESTRINGIDA (Data Center)"
    if x < 50 and y < 50:
        return "Oficinas"
    if x >= 50 and y < 50:
        return "Sala de reuniones"
    return "Recepcion / Pasillo"

def registrar(lista, texto, maximo):
    lista.insert(0, texto)
    while len(lista) > maximo:
        lista.pop()

def alerta(texto):
    print("*** ALERTA: " + texto + " ***")
    registrar(alertas, texto, 10)
    try:
        cli["c"].send("ALERTA;" + texto + "\n")
    except:
        print("[DASH] No se pudo notificar la alerta al Relay")

def procesar(linea):
    p = linea.split(";")
    if len(p) < 5:
        return
    bid = p[0]
    x = int(p[1])
    y = int(p[2])
    act = p[3]
    seq = int(p[4])
    e = empleados.get(bid)
    if e is None:
        e = {"act": act, "entrada": -1, "alertado": False}
        empleados[bid] = e
    zona = zonaDe(x, y)
    e["x"] = x
    e["y"] = y
    e["zona"] = zona
    e["seq"] = seq
    texto = bid + " | (" + str(x) + "," + str(y) + ") m | " + zona + " | " + act + " | seq " + str(seq)
    print("[DASH] " + texto)
    registrar(eventos, texto, 15)
    if x >= 70 and y >= 70:
        if e["entrada"] < 0:
            e["entrada"] = seq
            e["alertado"] = False
            print("[DASH] " + bid + " ingreso a zona restringida")
        t = seq - e["entrada"]
        e["tz"] = t
        if t > LIMITE_ZONA and not e["alertado"]:
            alerta(bid + " lleva " + str(t) + " s en zona restringida")
            e["alertado"] = True
    else:
        if e["entrada"] >= 0:
            print("[DASH] " + bid + " salio de la zona restringida tras " + str(seq - e["entrada"]) + " s")
        e["entrada"] = -1
        e["alertado"] = False
        e["tz"] = 0
    if e["act"] == "En reposo" and act == "Alta actividad":
        alerta(bid + " actividad anormal (En reposo -> Alta actividad)")
    e["act"] = act

def onChange(state):
    print("[DASH] Estado TCP con Relay = " + str(state))

def onReceive(data):
    st["ultimoRx"] = st["ciclos"]
    for linea in str(data).split("\n"):
        if len(linea.strip()) > 0:
            st["rx"] += 1
            procesar(linea.strip())

def conectar():
    print("[DASH] Conectando con Tracker Relay [" + RELAY_IP + "]:" + str(RELAY_PORT))
    c = TCPClient()
    c.onConnectionChange(onChange)
    c.onReceive(onReceive)
    c.connect(RELAY_IP, RELAY_PORT)
    cli["c"] = c
    sleep(2)
    try:
        c.send("DASHBOARD PC7 MAD lista\n")
    except:
        pass

def main():
    conectar()
    while True:
        sleep(1)
        st["ciclos"] += 1
        if st["ciclos"] - st["ultimoRx"] > 15:
            print("[DASH] Sin datos del Relay en 15 s, reconectando...")
            try:
                cli["c"].close()
            except:
                pass
            conectar()
            st["ultimoRx"] = st["ciclos"]

if __name__ == "__main__":
    main()
```

</details>

