# Servidor de comunicaciones y enrutamiento (TAJIA-FW)

TAJIA-FW hace en el entorno virtual el papel del firewall FortiGate de la SA1. Une las tres zonas (WAN, LAN y DMZ), enruta entre ellas, hace NAT hacia Internet, publica el servidor web y aplica las reglas de filtrado de la SA1.

## Elección del sistema

| Opción | Ventajas | Inconvenientes |
|--------|----------|----------------|
| **Ubuntu Server 24.04 + ufw (elegida)** | Ya está en la SA1 (servidores de la DMZ), es gratuito, gasta muy poco (1 GB), ufw viene instalado y es el firewall que hemos trabajado en clase. Cada regla es un comando corto y fácil de explicar | Se configura por consola, y el NAT no tiene comando propio: se escribe en `/etc/ufw/before.rules` |
| pfSense | Interfaz web cómoda | Es otro sistema más que aprender, y las reglas quedan en la web y no en un fichero que se pueda documentar |
| Windows Server con RRAS | Entorno gráfico | Necesita mucha más RAM y licencia, y es menos habitual como firewall perimetral |

En la empresa real seguiría el **FortiGate FG-40F** del presupuesto. La configuración es equivalente: tres zonas, NAT, publicación de servicios y las mismas reglas.

## Interfaces

| Interfaz | Adaptador VirtualBox | Zona | IP |
|----------|----------------------|------|----|
| `enp0s3` | NAT | WAN | 10.0.2.15/24 (DHCP), puerta de enlace 10.0.2.2 |
| `enp0s8` | Red interna `LAN-TAJIA` (MAC 08:00:27:00:01:01) | LAN | 192.168.1.1/24 |
| `enp0s9` | Red interna `DMZ-TAJIA` (MAC 08:00:27:16:00:01) | DMZ | 172.16.0.1/24 |

Antes de configurar se comprueba con `ip link` que cada interfaz tiene la MAC de la tabla (imprevisto I-5).

## 1. Direcciones IP – `/etc/netplan/50-cloud-init.yaml`

```yaml
network:
  version: 2
  ethernets:
    enp0s3:            # WAN
      dhcp4: true
    enp0s8:            # LAN
      dhcp4: false
      addresses: [192.168.1.1/24]
    enp0s9:            # DMZ
      dhcp4: false
      addresses: [172.16.0.1/24]
```

```bash
sudo hostnamectl set-hostname tajia-fw
sudo netplan apply
ip -br addr
```

## 2. Activar el enrutamiento – `/etc/sysctl.d/99-tajia-router.conf`

```ini
net.ipv4.ip_forward = 1
```

```bash
sudo sysctl --system
sysctl net.ipv4.ip_forward     # debe mostrar = 1
```

Sin esta línea, Linux no reenvía paquetes de una interfaz a otra y TAJIA-FW no haría de router.

Como ufw carga su propio fichero de ajustes al arrancar, también se quita el `#` de la línea `net/ipv4/ip_forward=1` en `/etc/ufw/sysctl.conf`. Así el enrutamiento sigue activo después de activar ufw.

## 3. Tabla de enrutamiento

TAJIA-FW está conectado directamente a las tres redes, así que **no hacen falta rutas estáticas**: las rutas de red se crean solas al poner las IP, y la ruta por defecto la da el DHCP de la WAN.

| Destino | Por dónde sale | Origen de la ruta |
|---------|----------------|-------------------|
| 192.168.1.0/24 | `enp0s8` | Red conectada |
| 172.16.0.0/24 | `enp0s9` | Red conectada |
| 10.0.2.0/24 | `enp0s3` | Red conectada |
| 0.0.0.0/0 (por defecto) | 10.0.2.2 por `enp0s3` | DHCP de la WAN |

En el resto de equipos solo hay que poner la puerta de enlace: 192.168.1.1 en la LAN y 172.16.0.1 en la DMZ. Ningún equipo interno necesita rutas adicionales.

Comprobación: `ip route`.

## 4. NAT y filtrado con ufw

Las reglas trasladan la tabla de reglas de la SA1 ([03-disseny-xarxa.md](../sprint-1/bloc-2/03-disseny-xarxa.md)). Se ha añadido la salida limitada de la DMZ a Internet (ver [07-seguiment-incidencies.md](07-seguiment-incidencies.md), cambio C-5).

En ufw, las reglas `allow` normales controlan el tráfico **dirigido al propio firewall**, y las reglas `route allow` controlan el tráfico **que atraviesa el firewall entre zonas**. Las respuestas a una conexión ya permitida pasan solas: ufw ya trae esa regla.

### 4.1. Políticas por defecto

```bash
sudo ufw default deny incoming     # nada entra al firewall salvo lo permitido
sudo ufw default allow outgoing    # el firewall puede salir (actualizaciones)
sudo ufw default deny routed       # nada pasa entre zonas salvo lo permitido
```

### 4.2. NAT – `/etc/ufw/before.rules`

ufw no tiene comandos para el NAT, así que se añade este bloque **al principio** del fichero, antes de la línea `*filter`:

```
# NAT de TAJIA-FW
*nat
:PREROUTING ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]

# Publicación de servicios de la DMZ
-A PREROUTING -i enp0s3 -p tcp -m multiport --dports 80,443 -j DNAT --to-destination 172.16.0.10
-A PREROUTING -i enp0s3 -p tcp -m multiport --dports 25,587,993 -j DNAT --to-destination 172.16.0.11

# Las redes privadas salen a Internet con la IP de la WAN
-A POSTROUTING -o enp0s3 -j MASQUERADE

COMMIT
```

### 4.3. Reglas de filtrado

```bash
# Tráfico dirigido al propio firewall
sudo ufw allow in on enp0s8 to any port 22 proto tcp                          # SSH solo desde la LAN

# LAN -> Internet y LAN -> DMZ (administración)
sudo ufw route allow in on enp0s8 out on enp0s3
sudo ufw route allow in on enp0s8 out on enp0s9

# DMZ -> Internet: DNS, actualizaciones y correo saliente
sudo ufw route allow in on enp0s9 out on enp0s3 to any port 53
sudo ufw route allow in on enp0s9 out on enp0s3 to any port 80,443,25 proto tcp

# Internet -> DMZ: solo los servicios publicados
sudo ufw route allow in on enp0s3 out on enp0s9 to 172.16.0.10 port 80,443 proto tcp
sudo ufw route allow in on enp0s3 out on enp0s9 to 172.16.0.11 port 25,587,993 proto tcp

# Lo que no está permitido arriba se descarta (política deny routed):
# Internet -> LAN, DMZ -> LAN e Internet -> DMZ en otros puertos
```

Las reglas de Internet → DMZ van a la IP interna del servidor porque el NAT del apartado 4.2 ya ha cambiado el destino antes de que se aplique el filtrado. El ping al firewall lo permite ufw por defecto.

### 4.4. Activar y comprobar

```bash
sudo ufw enable
sudo ufw status verbose     # políticas por defecto y reglas
sudo ufw status numbered    # reglas numeradas, para borrar una con: sudo ufw delete <número>
sudo iptables -t nat -L -n  # comprueba que el NAT de before.rules se ha cargado
```

Si se cambia `before.rules` con ufw ya activo, se aplica con `sudo ufw reload`.

### Correspondencia con las reglas de la SA1

| Origen → Destino (SA1) | Permitido en la SA1 | Regla en TAJIA-FW |
|------------------------|---------------------|-------------------|
| Internet → DMZ | Solo HTTP, HTTPS y correo | DNAT en `before.rules` + `ufw route allow` hacia 172.16.0.10 y 172.16.0.11 en esos puertos |
| Internet → LAN | Nada | Política `deny routed` |
| LAN → DMZ | Sí | `ufw route allow in on enp0s8 out on enp0s9` |
| DMZ → LAN | Nada | Política `deny routed`. Solo pasan las respuestas a conexiones iniciadas desde la LAN |
| LAN → Internet | Sí, con NAT | `ufw route allow in on enp0s8 out on enp0s3` + `MASQUERADE` en `before.rules` |
| DMZ → Internet | *No figuraba* | **Añadido:** solo DNS, HTTP/HTTPS (actualizaciones) y SMTP |

Los cambios respecto a la SA1 (firewall virtual en lugar del FortiGate, salida limitada de la DMZ y reglas del correo ya preparadas) están explicados en [07-seguiment-incidencies.md](07-seguiment-incidencies.md), cambios C-2, C-3 y C-5.

## 5. Acceso desde el anfitrión al servidor web (prueba Internet → DMZ)

La WAN es el NAT de VirtualBox, así que desde fuera no se puede llegar a 10.0.2.15. Para simular un cliente de Internet se añade una redirección de puertos en el adaptador NAT de TAJIA-FW (con la VM apagada):

```bash
VBoxManage modifyvm TAJIA-FW --natpf1 "web,tcp,,8080,,80"
```

El recorrido es: navegador del anfitrión `http://localhost:8080` → VirtualBox → TAJIA-FW:80 → DNAT → TAJIA-SRV-WEB:80.

En TAJIA-SRV-WEB, para tener una página de prueba:

```bash
sudo apt install apache2
echo "<h1>Tajia Microsystems - Servidor web DMZ</h1>" | sudo tee /var/www/html/index.html
```

## Capturas a añadir

En `img/sprint-2/`, cada una con su explicación:

- `fw-ip-route.png`: `ip -br addr` e `ip route` en TAJIA-FW.
- `fw-ufw-status.png`: `sudo ufw status verbose` con las reglas cargadas.
- `fw-web-desde-host.png`: navegador del anfitrión mostrando la web de la DMZ por `localhost:8080`.
