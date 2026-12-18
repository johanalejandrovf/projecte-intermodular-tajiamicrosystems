# Configuración de la red: LAN, DMZ y direccionamiento IP

La red del entorno virtual reproduce las tres zonas de la SA1 con **las mismas direcciones**. Diseño original: [03-disseny-xarxa.md](../sprint-1/bloc-2/03-disseny-xarxa.md) y [04-adrecament-ip.md](../sprint-1/bloc-2/04-adrecament-ip.md).

## Diagrama del entorno virtual

```mermaid
flowchart TB
    INET((Internet))
    subgraph HOST["Anfitrión PC-B (VirtualBox)"]
        NAT["NAT de VirtualBox<br/>puerta de enlace 10.0.2.2"]
        FW["TAJIA-FW<br/>Ubuntu Server 24.04<br/>enp0s3 10.0.2.15 (WAN)<br/>enp0s8 192.168.1.1 (LAN)<br/>enp0s9 172.16.0.1 (DMZ)"]
        subgraph DMZ["Red interna DMZ-TAJIA · 172.16.0.0/24"]
            WEB["TAJIA-SRV-WEB<br/>172.16.0.10"]
            MAIL["TAJIA-SRV-MAIL<br/>172.16.0.11<br/>(sprint posterior)"]
        end
        subgraph LAN["Red interna LAN-TAJIA · 192.168.1.0/24"]
            DOM["TAJIA-SRV-DOM<br/>192.168.1.10<br/>DHCP"]
            GES["TAJIA-GES-01<br/>192.168.1.30 (reserva)"]
            IMPL["TAJIA-IMPL-01<br/>192.168.1.60 (reserva)"]
        end
    end
    INET --- NAT --- FW
    FW --- WEB
    FW -.- MAIL
    FW --- DOM
    FW --- GES
    FW --- IMPL
```

El diagrama de la red completa de la empresa (todos los departamentos) sigue siendo el de la SA1:

![Esquema de red de Tajia Microsystems S.L.](../../img/diagrama-red.png)

*Figura 1. Red completa de la empresa diseñada en la SA1. En el entorno virtual se montan el firewall, la DMZ, el servidor interno y un puesto de Gestión y otro de Implantación.*

## Redes

| Zona | Red | Máscara | Puerta de enlace | Implementación en VirtualBox | Asignación de IP |
|------|-----|---------|------------------|------------------------------|------------------|
| WAN | 10.0.2.0/24 | 255.255.255.0 | 10.0.2.2 | Adaptador NAT de TAJIA-FW | DHCP de VirtualBox |
| LAN | 192.168.1.0/24 | 255.255.255.0 | 192.168.1.1 | Red interna `LAN-TAJIA` | Servidores fijos y clientes por DHCP con reserva |
| DMZ | 172.16.0.0/24 | 255.255.255.0 | 172.16.0.1 | Red interna `DMZ-TAJIA` | Fija |

## Tabla de direccionamiento del entorno virtual

| Equipo | Interfaz | IP / prefijo | Puerta de enlace | DNS | Cómo se asigna |
|--------|----------|--------------|------------------|-----|----------------|
| TAJIA-FW | enp0s3 (WAN) | 10.0.2.15/24 | 10.0.2.2 | El que da VirtualBox | DHCP (NAT de VirtualBox) |
| TAJIA-FW | enp0s8 (LAN) | 192.168.1.1/24 | — | — | Fija (netplan) |
| TAJIA-FW | enp0s9 (DMZ) | 172.16.0.1/24 | — | — | Fija (netplan) |
| TAJIA-SRV-WEB | enp0s3 | 172.16.0.10/24 | 172.16.0.1 | 8.8.8.8 | Fija (netplan) |
| TAJIA-SRV-DOM | Ethernet | 192.168.1.10/24 | 192.168.1.1 | 8.8.8.8 (127.0.0.1 desde el Sprint 3) | Fija |
| TAJIA-GES-01 | Ethernet | 192.168.1.30/24 | 192.168.1.1 | 192.168.1.10, 8.8.8.8 | Reserva DHCP |
| TAJIA-IMPL-01 | Ethernet | 192.168.1.60/24 | 192.168.1.1 | 192.168.1.10, 8.8.8.8 | Reserva DHCP |

Las direcciones coinciden una a una con la tabla de la SA1. El único cambio es **cómo** reciben la IP los clientes: antes era fija y ahora es una reserva DHCP que da la misma dirección. Se justifica en [05-dhcp.md](05-dhcp.md) y en [07-seguiment-incidencies.md](07-seguiment-incidencies.md).

## Configuración de nombre e IP de cada equipo (tarea 3)

### TAJIA-SRV-WEB (Ubuntu Server) – `/etc/netplan/50-cloud-init.yaml`

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [172.16.0.10/24]
      routes:
        - to: default
          via: 172.16.0.1
      nameservers:
        addresses: [8.8.8.8]
```

```bash
sudo hostnamectl set-hostname tajia-srv-web
sudo netplan apply
```

En Linux escribimos el nombre en minúsculas (`tajia-srv-web`), que es lo habitual. Es el mismo nombre de la SA1.

### TAJIA-SRV-DOM (Windows Server) – entorno gráfico

1. **Nombre:** *Administrador del servidor → Servidor local →* clic en el nombre del equipo *→ Cambiar*. Se escribe `TAJIA-SRV-DOM`, se acepta y se reinicia.
2. **IP fija:** *Panel de control → Redes e Internet → Centro de redes y recursos compartidos → Cambiar configuración del adaptador →* clic derecho en *Ethernet → Propiedades → Protocolo de Internet versión 4 (TCP/IPv4) → Propiedades*. Se marca *Usar la siguiente dirección IP* y se rellena:

| Campo | Valor |
|-------|-------|
| Dirección IP | 192.168.1.10 |
| Máscara de subred | 255.255.255.0 |
| Puerta de enlace predeterminada | 192.168.1.1 |
| Servidor DNS preferido | 8.8.8.8 |

### Clientes Windows 11

*Configuración → Sistema → Información → Cambiar el nombre de este equipo*. Se escribe `TAJIA-GES-01` (en el otro cliente, `TAJIA-IMPL-01`) y se reinicia.

La IP se deja en **automática (DHCP)**, que es como viene por defecto. La reserva del servidor les da siempre su dirección de departamento.

La configuración de TAJIA-FW está en [04-servidor-comunicacions.md](04-servidor-comunicacions.md).

## Comprobaciones previstas

Se hacen y se documentan como evidencia del RA4.

| Desde | Hacia | Resultado esperado |
|-------|-------|--------------------|
| TAJIA-GES-01 | 192.168.1.1 y 192.168.1.10 | Responde (misma red) |
| TAJIA-GES-01 | 172.16.0.10 | Responde (LAN → DMZ permitido) |
| TAJIA-GES-01 | 8.8.8.8 | Responde (LAN → Internet con NAT) |
| TAJIA-SRV-WEB | 192.168.1.10 | **No responde** (DMZ → LAN bloqueado) |
| Anfitrión (navegador) | `http://localhost:8080` | Página de prueba de TAJIA-SRV-WEB (Internet → DMZ por la redirección de puertos) |

Los Windows bloquean el ping entrante por defecto. Para la prueba se activa la regla *«Archivos e impresoras compartidos (solicitud de eco: ICMPv4 de entrada)»* del firewall de Windows.

## Capturas a añadir

En `img/sprint-2/`, cada una con su explicación:

- `red-fw-ip.png`: `ip -br addr` en TAJIA-FW con las tres interfaces.
- `red-dom-ipconfig.png`: `ipconfig /all` en TAJIA-SRV-DOM.
- `red-cliente-ipconfig.png`: `ipconfig /all` en TAJIA-GES-01 con la IP recibida por DHCP.
