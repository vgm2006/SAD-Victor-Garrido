# Práctica 4 · Cortafuegos con `nftables` (`input`, `forward`, persistencia y depuración)

Topología de referencia:
* **cliente:** `203.0.113.50`
* **dmz-vpn:** `203.0.113.10` (interfaz de gestión `enp0s3`, red externa `enp0s8` / `EXT`, red interna `enp0s9` / `LAN`)
* **srv-hmi:** `10.0.20.20`

---

## Parte A · Cortafuegos del propio equipo (cadena `input`)

### A.1 Tabla de reglas

| # | Origen | Protocolo / puerto | Acción | Motivo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | cualquiera (conexiones ya aceptadas) | estado `established,related` | `accept` | Que vuelvan las respuestas |
| 2 | interfaz de gestión `enp0s3` | cualquiera | `accept` | Para no quedarnos sin acceso |
| 3 | `203.0.113.50` (`cliente`) | `tcp` puerto `22` (SSH) | `accept` | Administrar `dmz-vpn` por SSH solo desde `cliente` |
| 4 | cualquiera | `icmp type echo-request` (ping) | `accept` | Permitir diagnóstico con `ping` hacia `dmz-vpn` |
| 5 | cualquiera | `udp` puerto `1194` (OpenVPN) | `accept` | Mantener operativo el servicio OpenVPN de la Práctica 2 |


### A.2 Escribir las reglas y pregunta de comprobación

```bash
sudo nft flush ruleset
sudo nft add table inet practica
sudo nft add chain inet practica input '{ type filter hook input priority 0 ; policy accept ; }'

# Reglas de la tabla
sudo nft add rule inet practica input ct state established,related accept
sudo nft add rule inet practica input iifname "enp0s3" accept
sudo nft add rule inet practica input ip saddr 203.0.113.50 tcp dport 22 accept
sudo nft add rule inet practica input icmp type echo-request accept
sudo nft add rule inet practica input udp dport 1194 accept

# Cambiar política por defecto a drop al final
sudo nft add chain inet practica input '{ policy drop ; }'
sudo nft -a list ruleset
```

**Pregunta de comprobación — ¿Qué habría pasado si hubieras puesto `policy drop` antes de la regla 2?**  
Si pones `policy drop` antes de añadir la regla de `enp0s3` (y de `established,related` o SSH), cualquier paquete nuevo que no coincida con las reglas ya cargadas en ese momento se descartaría. Si estabas conectado por SSH a través de una interfaz distinta a `enp0s3` o la regla de gestión aún no existía, **perderías el acceso remoto al equipo** y te quedarías bloqueado.

### A.3 Comprobaciones desde `cliente`

```bash
ping -c 2 203.0.113.10
nmap -Pn -p 22,80,1194 203.0.113.10
ssh <usuario>@203.0.113.10
```

| Prueba | Resultado esperado | Resultado obtenido |
| :--- | :--- | :--- |
| `ping` | 2 paquetes enviados, 2 recibidos (`0% packet loss`), respuesta ICMP echo-reply | Responde con `0% packet loss` |
| `ssh` (`22/tcp`) | Conexión establecida desde `203.0.113.50` (`open` en `nmap`) | Acceso SSH funcional desde `cliente` |
| puerto `80` (`80/tcp`) | Descartado silenciosamente por `policy drop` (`filtered` en `nmap`) | `80/tcp filtered http` |

**Salida de `nmap` (ejemplo esperado):**
```text
PORT     STATE    SERVICE
22/tcp   open     ssh
80/tcp   filtered http
1194/tcp open|filtered openvpn
```

**¿Qué significa `filtered` en `nmap`?**  
Significa que `nmap` no puede determinar si el puerto está abierto o cerrado porque los paquetes sondeados no reciben respuesta (o reciben un mensaje de error de filtrado) debido a que un cortafuegos o regla de red está bloqueando o descartando el tráfico.

---

## Parte B · Cortafuegos de paso (cadena `forward`)

### B.1 Tabla de reglas equivalente (`forward`)

| # | Origen | Destino | Protocolo / puerto | Acción | Motivo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | cualquiera (conexiones ya aceptadas) | cualquiera | estado `established,related` | `accept` | Permitir respuestas de conexiones ya aceptadas |
| 2 | `203.0.113.50` (`cliente`) | `10.0.20.20` (`srv-hmi`) | `tcp` puerto `8080` | `accept` | Permitir que `cliente` acceda al servicio web (`8080/tcp`) de `srv-hmi` |
| 3 | `203.0.113.50` (`cliente`) | `10.0.20.20` (`srv-hmi`) | `icmp type echo-request` (ping) | `accept` | Permitir `ping` desde `cliente` hacia `srv-hmi` |
| 4 | resto de tráfico `EXT` ↔ `LAN` | resto | cualquiera | `drop` (`policy drop`) | Descartar todo lo demás entre `EXT` y `LAN` |

### B.2 Escribir las reglas y comprobar

```bash
sudo nft add chain inet practica forward '{ type filter hook forward priority 0 ; policy accept ; }'

sudo nft add rule inet practica forward ct state established,related accept
sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept

sudo nft add chain inet practica forward '{ policy drop ; }'

# Pruebas desde cliente
curl -m 5 http://10.0.20.20:8080/
ping -c 2 10.0.20.20
nmap -Pn -p 22,8080 10.0.20.20

# Inspección con handles
sudo nft -a list chain inet practica forward
```

**Salida de `sudo nft -a list chain inet practica forward`:**
```nft
table inet practica {
	chain forward { # handle 2
		type filter hook forward priority filter; policy drop;
		ct state established,related accept # handle 9
		ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept # handle 10
		ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept # handle 11
	}
}
```

### B.3 Qué pasa si falta la regla de estado (`established,related`)

Pasos en laboratorio:
1. En `srv-hmi`: `sudo tcpdump -ni any tcp port 8080`
2. En `dmz-vpn`: localizar el `handle` de la regla `ct state established,related accept` con `sudo nft -a list chain inet practica forward` y borrarla con `sudo nft delete rule inet practica forward handle <número>`.
3. En `cliente`: `curl -m 5 http://10.0.20.20:8080/`

**Respuestas:**
* **¿Qué ve el cliente?** `curl` espera hasta agotar los 5 segundos (`-m 5`) y falla con *timeout* (`Operation timed out` / `Connection timed out`), sin recibir respuesta HTTP.
* **¿Qué ves en `tcpdump`?** Se ven llegar los paquetes `TCP SYN` procedentes de `203.0.113.50` hacia `10.0.20.20:8080`, y cómo `srv-hmi` envía de vuelta `TCP SYN-ACK` (con retransmisiones) hacia `203.0.113.50`.
* **¿Llega el `SYN` a `srv-hmi`?** **Sí**, porque la regla de ida (`ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept`) sigue activa.
* **¿Qué hace `srv-hmi` y por qué no llega la respuesta?** `srv-hmi` acepta el `SYN` y responde con `SYN-ACK`. Sin embargo, al pasar ese paquete de vuelta por `dmz-vpn` (`forward`), ya no coincide con la regla de ida (`saddr` ahora es `10.0.20.20` y `dport` es el puerto efímero del cliente), y al haberse borrado `ct state established,related accept`, la `policy drop` de `forward` descarta el `SYN-ACK`. Sin `SYN-ACK`, el `handshake` TCP nunca se completa.

**Captura de `tcpdump` (ejemplo esperado):**
```text
IP 203.0.113.50.54322 > 10.0.20.20.8080: Flags [S], seq 123456789, win 64240, length 0
IP 10.0.20.20.8080 > 203.0.113.50.54322: Flags [S.], seq 987654321, ack 123456790, win 65160, length 0
IP 10.0.20.20.8080 > 203.0.113.50.54322: Flags [S.], seq 987654321, ack 123456790, win 65160, length 0
```

4. Restaurar la regla al principio de `forward`:
```bash
sudo nft insert rule inet practica forward ct state established,related accept
curl -m 5 http://10.0.20.20:8080/
```

### B.4 `DROP` frente a `REJECT`

```bash
# Pruebas (borrar la regla anterior entre prueba y prueba usando su handle)
sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 22 drop
sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 22 reject
sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 22 reject with tcp reset

# Comandos ejecutados desde cliente
time curl -m 5 http://10.0.20.20:22/
nmap -Pn -p 22 10.0.20.20
```

| Acción | `curl`: ¿cuánto tarda? ¿qué error? | `nmap`: estado del puerto |
| :--- | :--- | :--- |
| `drop` | Tarda el máximo del timeout (`~5.0 s` con `-m 5`) y falla por **tiempo agotado** (`Operation timed out` / `Connection timed out`). | `filtered` |
| `reject` | Responde **inmediatamente** (`< 0.1 s`) con error de **destino/administrativamente prohibido** (`No route to host` / `Connection refused` según ICMP/tipo de reject). | `filtered` |
| `reject with tcp reset` | Responde **inmediatamente** (`< 0.1 s`) con **conexión rechazada** (`Connection refused`) al recibir un paquete `TCP RST`. | `closed` |

**¿Cuál elegirías hacia Internet y cuál hacia los usuarios de la LAN?**
* **Hacia Internet:** **`drop`** (o `policy drop`). Evita confirmar de forma explícita qué hosts o puertos existen, reduce el ruido y obliga a los escáneres a esperar timeouts en lugar de obtener respuestas inmediatas.
* **Hacia usuarios de la LAN:** **`reject`** (o `reject with tcp reset` en TCP). Las aplicaciones legítimas de la red interna reciben un error inmediato en vez de quedarse colgadas esperando un timeout, lo que mejora la experiencia de usuario y facilita el diagnóstico local.

### B.5 Contadores y registro

```bash
sudo nft add rule inet practica forward limit rate 5/minute log prefix '"FW-DROP-FWD: "' counter
nmap -Pn -p 20-30 10.0.20.20
sudo journalctl -k | grep FW-DROP
sudo nft list chain inet practica forward
```

**Línea de registro de ejemplo:**
```text
Dec 14 16:20:01 dmz-vpn kernel: FW-DROP-FWD: IN=enp0s8 OUT=enp0s9 MAC=... SRC=203.0.113.50 DST=10.0.20.20 LEN=44 TOS=0x00 PREC=0x00 TTL=63 ID=12345 PROTO=TCP SPT=45678 DPT=22 WINDOW=1024 RES=0x00 SYN URGP=0
```

**Explicación de campos y contador:**
* **`IN`:** interfaz de entrada por la que llegó el paquete al cortafuegos (p. ej., `enp0s8`).
* **`OUT`:** interfaz de salida por la que se iba a encaminar el paquete (p. ej., `enp0s9`).
* **`SRC`:** dirección IP de origen del paquete (`203.0.113.50`).
* **`DST`:** dirección IP de destino del paquete (`10.0.20.20`).
* **`PROTO`:** protocolo de transporte/red (`TCP`, `UDP`, `ICMP`).
* **`DPT`:** puerto de destino (`22`, en protocolos con puertos como TCP/UDP).
* **Qué cuenta el `counter`:** contabiliza el **número total de paquetes (`packets`) y bytes (`bytes`)** que coinciden con esa regla (a diferencia del `log`, que está limitado a `5/minute`, el contador registra todos los paquetes descartados que llegan a la regla).

---

## Parte C · Fichero y persistencia

### C.1 Archivo `~/practica4.nft`

```nft
#!/usr/sbin/nft -f
flush ruleset

table inet practica {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iifname "enp0s3" accept
    ip saddr 203.0.113.50 tcp dport 22 accept
    icmp type echo-request accept
    udp dport 1194 accept
  }

  chain forward {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept
    ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
    ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept
  }
}
```

### C.2–C.4 Validación, error provocado y carga

```bash
# Comprobar sintaxis sin aplicar
sudo nft -c -f ~/practica4.nft

# Cargar reglas
sudo nft -f ~/practica4.nft

# Pruebas de Parte A y Parte B
ssh <usuario>@203.0.113.10 "echo ok"
curl -m 5 http://10.0.20.20:8080/
```

**Error provocado a propósito (ejemplo con `acceppt` en lugar de `accept`):**
```text
/home/usuario/practica4.nft:10:36-42: Error: syntax error, unexpected junk
    ip saddr 203.0.113.50 tcp dport 22 acceppt
                                       ^^^^^^^
```

**¿Qué ventaja tiene cargar el fichero entero frente a ir añadiendo reglas una a una?**  
Garantiza una **aplicación atómica, ordenada y reproducible** de todo el conjunto de reglas (`flush ruleset` seguido de la carga completa), evita estados intermedios inseguros o errores de orden si algo falla a mitad de ejecución, permite validar la sintaxis previamente con `nft -c` y facilita el control de versiones (como en Git) y la persistencia tras reinicios.

---

## Parte D · Caza de errores (`~/roto.nft`)

### D.1–D.4 Diagnóstico y corrección paso a paso

Al cargar `~/roto.nft` y probar desde `cliente` (`203.0.113.50`), fallan tanto el acceso por SSH (`22/tcp`) a `dmz-vpn`, como el `ping` y la web (`8080/tcp`) hacia `srv-hmi` (`10.0.20.20`).

1. **Error 1 — Regla `drop` previa en `forward` bloqueando toda la subred `203.0.113.0/24`:**
   * **Síntoma:** Desde `cliente` (`203.0.113.50`) ni el acceso web (`8080/tcp`) ni el `ping` hacia `10.0.20.20` (`srv-hmi`) funcionan (dan *timeout*).
   * **Cómo se descubrió:** Ejecutando `sudo nft list ruleset` se observa que el `counter` de `ip saddr 203.0.113.0/24 counter drop` incrementa con cada intento, mientras que el contador de `ip saddr $CLIENTE ip daddr $HMI tcp dport 8080 counter accept` permanece en `0`.
   * **Causa:** Como "el primer veredicto gana", la regla `drop` para `203.0.113.0/24` se evalúa antes que la regla `accept` de `8080/tcp`, descartando el tráfico de `203.0.113.50` antes de que llegue a permitirse.
   * **Arreglo:** Eliminar la línea `ip saddr 203.0.113.0/24 counter drop` (la cadena ya cuenta con `policy drop`).

2. **Error 2 — SSH (`22/tcp`) hacia `dmz-vpn` restringido a la interfaz `$LAN` en lugar de `$EXT` / `$CLIENTE`:**
   * **Síntoma:** Desde `cliente` (`203.0.113.50`), `ssh` y `nmap -p 22` hacia `dmz-vpn` (`203.0.113.10`) quedan filtrados / sin respuesta.
   * **Cómo se descubrió:** Con `sudo nft list ruleset` se comprueba que el contador de `iifname $LAN tcp dport 22 counter accept` no aumenta cuando `cliente` intenta conectarse.
   * **Causa:** La regla de `input` solo acepta conexiones al puerto `22` que entren por `$LAN` (`enp0s9`), pero `cliente` se encuentra en la red externa (`$EXT` / `enp0s8`).
   * **Arreglo:** Sustituir `iifname $LAN tcp dport 22 counter accept` por `iifname $EXT ip saddr $CLIENTE tcp dport 22 counter accept` (o `ip saddr $CLIENTE tcp dport 22 counter accept`).

3. **Error 3 — Falta la regla de `ping` (`echo-request`) y la regla de estado (`established,related`) en `forward`:**
   * **Síntoma:** Tras corregir el Error 1, el puerto `8080/tcp` responde (si hay regla de vuelta o tras añadirla), pero `ping -c 2 10.0.20.20` desde `cliente` sigue sin funcionar. Además, sin `ct state established,related accept` en `forward`, los paquetes de respuesta desde `srv-hmi` hacia `cliente` se descartan por `policy drop`.
   * **Cómo se descubrió:** Ejecutando `sudo nft list ruleset` se ve que no existe ninguna regla en `forward` para tráfico ICMP (`echo-request`) hacia `$HMI` ni regla `ct state established,related accept`; y con `sudo tcpdump -ni any icmp` en `srv-hmi` se comprueba que los paquetes no pasan o su respuesta no regresa.
   * **Causa:** Omisión de la regla de aceptación para `icmp type echo-request` entre `$CLIENTE` y `$HMI` y de la regla `ct state established,related accept` en `forward`.
   * **Arreglo:** Añadir `ct state established,related accept` al inicio de `forward` y añadir `ip saddr $CLIENTE ip daddr $HMI icmp type echo-request counter accept`.

**Versión corregida de `~/roto.nft`:**
```nft
#!/usr/sbin/nft -f
flush ruleset

define EXT     = "enp0s8"
define LAN     = "enp0s9"
define CLIENTE = 203.0.113.50
define HMI     = 10.0.20.20

table inet practica {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iifname $EXT ip saddr $CLIENTE tcp dport 22 counter accept
    iifname $EXT icmp type echo-request counter accept
  }

  chain forward {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept
    ip saddr $CLIENTE ip daddr $HMI tcp dport 8080 counter accept
    ip saddr $CLIENTE ip daddr $HMI icmp type echo-request counter accept
  }
}
```

**Restauración de la Práctica 2 al finalizar:**
```bash
sudo nft -f ~/ruleset-p2.nft
```

---

## Preguntas de reflexión

1. **¿Por qué las reglas que protegen a `srv-hmi` van en `forward` y no en `input`?**  
   La cadena `input` filtra paquetes cuyo destino final es la propia máquina (`dmz-vpn`). El tráfico entre `cliente` y `srv-hmi` atraviesa `dmz-vpn` como router/cortafuegos de paso, por lo que pasa por el *hook* `forward`.

2. **¿Qué significa que "el primer veredicto gana"? Pon un ejemplo de tu práctica.**  
   Significa que, dentro de una cadena, cuando un paquete coincide con una regla que emite un veredicto terminal (como `accept` o `drop`), se aplica esa acción de inmediato y no se evalúan reglas posteriores para ese paquete. Un ejemplo es `roto.nft`: `ip saddr 203.0.113.0/24 counter drop` aparecía antes de la regla `tcp dport 8080 accept`, por lo que descartaba el paquete antes de llegar a la regla del puerto `8080`.

3. **En B.3 el fallo se ve en el servidor y no en el cliente. ¿Qué herramienta usaste para verlo y por qué es importante saber dónde mirar?**  
   Se usa `tcpdump` en `srv-hmi` (junto con `nft` y sus contadores en `dmz-vpn`). Saber dónde mirar es clave porque permite distinguir si el paquete ni siquiera llega al destino, si el destino sí responde pero el cortafuegos bloquea la vuelta, o si el problema es del servicio en el servidor.

4. **¿Qué diferencia hay entre `nmap` mostrando `filtered` y `closed`? ¿Qué información le das a un atacante en cada caso?**  
   * **`closed`:** el destino responde (por ejemplo, con `TCP RST`), lo que confirma que el host está activo y accesible en la red, pero no hay servicio escuchando en ese puerto.
   * **`filtered`:** no hay respuesta clara porque un cortafuegos bloquea o descarta el paquete (o devuelve un error de filtrado), lo que oculta si existe o no un servicio detrás del puerto.

5. **Si mañana añades un servicio nuevo en `srv-hmi`, ¿qué tendrías que tocar en el cortafuegos? ¿Y si lo olvidas?**  
   Tendrías que añadir en la cadena `forward` una regla `accept` explícita para el nuevo protocolo y puerto hacia `10.0.20.20` (desde los orígenes permitidos). Si lo olvidas, la `policy drop` de `forward` descartará las conexiones nuevas hacia ese puerto.

6. **¿Por qué se comprueba un fichero con `nft -c` antes de cargarlo?**  
   Porque `nft -c` verifica la sintaxis y validez del archivo sin aplicarlo al núcleo, evitando errores de escritura, cortes o reglas incompletas en un cortafuegos activo.
