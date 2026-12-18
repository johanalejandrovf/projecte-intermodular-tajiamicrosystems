# Máquinas virtuales y recursos asignados

Las cinco máquinas virtuales representan la infraestructura de la SA1 en un entorno de pruebas con **VirtualBox 7.x**. Los nombres siguen la convención de la SA1 (`TAJIA-<DEPARTAMENTO o FUNCIÓN>-<NÚMERO>`).

## Resumen

| VM | Función en la empresa | Sistema | vCPU | RAM | Disco (dinámico) | Anfitrión de construcción | Responsable |
|----|-----------------------|---------|------|-----|------------------|---------------------------|-------------|
| TAJIA-FW | Servidor de comunicaciones: router y firewall entre WAN, LAN y DMZ | Ubuntu Server 24.04 LTS | 1 | 1 GB | 10 GB | PC-A | Álvaro |
| TAJIA-SRV-WEB | Servidor web público (DMZ) | Ubuntu Server 24.04 LTS | 1 | 1 GB | 15 GB | PC-A | Álvaro |
| TAJIA-SRV-DOM | Servidor interno: DHCP (Sprint 2) y dominio y DNS (Sprint 3) | Windows Server 2025 Standard (con experiencia de escritorio) | 2 | 4 GB | 60 GB | PC-B | Juanjo |
| TAJIA-GES-01 | Puesto de Gestión | Windows 11 Pro | 2 | 4 GB | 64 GB | PC-B | Juanjo |
| TAJIA-IMPL-01 | Puesto de Implantación | Windows 11 Pro | 2 | 4 GB | 64 GB | PC-B | Juanjo |
| **Total** | | | **8** | **14 GB** | **213 GB máx.** (unos 75 GB reales) | | |

En la empresa real, la web y el correo de la DMZ ya son máquinas virtuales sobre un mismo equipo físico (el host de la DMZ de la SA1). En el entorno de pruebas, TAJIA-SRV-WEB es esa misma máquina virtual, solo que con menos recursos.

**Por qué estos recursos:**

- **Ubuntu Server sin entorno gráfico:** con 1 GB es suficiente para enrutar o servir una web de pruebas. Por eso las dos VM Linux son las más ligeras.
- **Windows Server 2025:** Microsoft pide como mínimo 2 GB y 32 GB de disco. Le damos 4 GB porque usamos la experiencia de escritorio para configurar el DHCP con la consola gráfica, y 60 GB para que quepan el dominio y las actualizaciones del Sprint 3.
- **Windows 11:** el mínimo oficial es 4 GB, 2 núcleos, 64 GB, TPM 2.0 y arranque seguro. No se puede bajar de ahí sin forzar el instalador (ver imprevisto I-3 del plan).

## Adaptadores de red y direcciones MAC

Fijamos la MAC de cada adaptador a mano en VirtualBox, por dos motivos. Primero, la reserva DHCP de cada cliente (se crea en el servidor DHCP, ver [05-dhcp.md](05-dhcp.md)) pide la MAC del equipo, y si VirtualBox la cambiara al importar la VM, el cliente perdería su IP reservada. Segundo, al importar las `.ova` sabemos qué interfaz es cada una. El patrón es `08:00:27:<red>:<host>`: `00:01` para la LAN 192.168.1.x y `16:00` para la DMZ 172.16.0.x.

| VM | Adaptador | Modo en VirtualBox | Red | Interfaz en el SO | MAC | IP |
|----|-----------|--------------------|-----|-------------------|-----|----|
| TAJIA-FW | 1 | NAT | WAN | `enp0s3` | automática | 10.0.2.15 (DHCP de VirtualBox) |
| TAJIA-FW | 2 | Red interna | `LAN-TAJIA` | `enp0s8` | 08:00:27:00:01:01 | 192.168.1.1/24 |
| TAJIA-FW | 3 | Red interna | `DMZ-TAJIA` | `enp0s9` | 08:00:27:16:00:01 | 172.16.0.1/24 |
| TAJIA-SRV-WEB | 1 | Red interna | `DMZ-TAJIA` | `enp0s3` | 08:00:27:16:00:10 | 172.16.0.10/24 |
| TAJIA-SRV-DOM | 1 | Red interna | `LAN-TAJIA` | Ethernet | 08:00:27:00:01:10 | 192.168.1.10/24 |
| TAJIA-GES-01 | 1 | Red interna | `LAN-TAJIA` | Ethernet | 08:00:27:00:01:30 | 192.168.1.30 (reserva DHCP) |
| TAJIA-IMPL-01 | 1 | Red interna | `LAN-TAJIA` | Ethernet | 08:00:27:00:01:60 | 192.168.1.60 (reserva DHCP) |

## Creación de las máquinas (tarea 1)

Se pueden crear con el asistente de VirtualBox o con `VBoxManage`. Con los comandos se ve exactamente qué configuración lleva cada VM y se puede repetir si hay que volver a crearla.

### TAJIA-FW

```bash
VBoxManage createvm --name TAJIA-FW --ostype Ubuntu_64 --register
VBoxManage modifyvm TAJIA-FW --memory 1024 --cpus 1 \
  --nic1 nat \
  --nic2 intnet --intnet2 LAN-TAJIA --macaddress2 080027000101 \
  --nic3 intnet --intnet3 DMZ-TAJIA --macaddress3 080027160001
```

### TAJIA-SRV-WEB

```bash
VBoxManage createvm --name TAJIA-SRV-WEB --ostype Ubuntu_64 --register
VBoxManage modifyvm TAJIA-SRV-WEB --memory 1024 --cpus 1 \
  --nic1 intnet --intnet1 DMZ-TAJIA --macaddress1 080027160010
```

### TAJIA-SRV-DOM

```bash
VBoxManage createvm --name TAJIA-SRV-DOM --ostype Windows2025_64 --register
VBoxManage modifyvm TAJIA-SRV-DOM --memory 4096 --cpus 2 \
  --nic1 intnet --intnet1 LAN-TAJIA --macaddress1 080027000110
```

### Clientes Windows 11

Es más cómodo crearlos con el asistente (tipo *Windows 11 (64-bit)*), porque activa solo EFI, arranque seguro y TPM 2.0. Después se cambia el adaptador 1 a *Red interna* `LAN-TAJIA` y se escribe la MAC de la tabla.

Los discos (VDI de tamaño dinámico) se crean desde el asistente o con `VBoxManage createmedium disk`, con los tamaños de la tabla resumen.

## Distribución e integración

En las semanas 1 a 3 cada VM se construye en el PC de su responsable. En la semana 4 se exportan como `.ova` y se importan en PC-B con la opción **«Incluir todas las direcciones MAC de los adaptadores de red»**. El motivo y los pasos están en el plan, [01-pla-intervencio.md](01-pla-intervencio.md#comunicación-entre-las-máquinas-virtuales).

## Copias y recuperación

| Momento | Instantánea | Exportación |
|---------|-------------|-------------|
| Después de instalar el SO (tarea 2) | `01-SO-instalado` | — |
| Después de configurar nombre e IP (tarea 3) | `02-nombre-ip` | `.ova` al disco externo |
| Antes y después de cada servicio (tareas 4, 6, 8) | `03-…`, `04-…` | `.ova` semanal al disco externo |

Las `.ova` y los discos `.vdi` **no se suben al repositorio**.

## Capturas a añadir durante la implantación

Se guardan en `img/sprint-2/` y se enlazan aquí con una explicación de lo que muestran:

- `vm-lista.png`: el gestor de VirtualBox con las cinco VM en PC-B.
- `vm-fw-red.png`: los tres adaptadores de red de TAJIA-FW.
- `vm-dom-red.png`: el adaptador de TAJIA-SRV-DOM en `LAN-TAJIA` con su MAC.
