# Seguimiento e incidencias que afectan al plan de intervención

## 1. Cambios respecto a la propuesta de la SA1

| Nº | Qué decía la SA1 | Qué hacemos en el Sprint 2 | Motivo | Documento |
|----|------------------|----------------------------|--------|-----------|
| C-1 | Todos los equipos de la LAN con IP fija | Clientes por **DHCP con reserva**. Servidores y firewall siguen con IP fija | El Sprint 2 pide un servicio DHCP. Las reservas mantienen las mismas IP por departamento y centralizan la configuración | [05-dhcp.md](05-dhcp.md) |
| C-2 | Firewall físico Fortinet FortiGate FG-40F | Servidor de comunicaciones **TAJIA-FW con Ubuntu Server 24.04 y ufw** | Es un entorno virtual. Mismas zonas, IP y reglas | [04-servidor-comunicacions.md](04-servidor-comunicacions.md) |
| C-3 | Dos servidores en la DMZ (web .10 y correo .11) | Solo se virtualiza **TAJIA-SRV-WEB**. La IP .11 y las reglas del correo quedan preparadas | Límite de 5 VM y de RAM del anfitrión. El correo se montará en un sprint posterior | [02-maquines-virtuals.md](02-maquines-virtuals.md) |
| C-4 | 24 puestos de trabajo | Se virtualizan **2 clientes representativos**: TAJIA-GES-01 y TAJIA-IMPL-01 | Con dos departamentos distintos se comprueba que cada uno recibe su rango. El resto sigue la misma configuración | [02-maquines-virtuals.md](02-maquines-virtuals.md) |
| C-5 | Reglas del firewall sin salida DMZ → Internet | Se permite **DMZ → Internet solo para DNS, HTTP/HTTPS y SMTP** | Los servidores de la DMZ usan el DNS 8.8.8.8 (SA1), necesitan actualizarse y el correo tiene que enviar mensajes | [04-servidor-comunicacions.md](04-servidor-comunicacions.md) |
| C-6 | DNS de la LAN: 192.168.1.10 | 192.168.1.10 **y 8.8.8.8 temporal** | El DNS de TAJIA-SRV-DOM se instala en el Sprint 3. Hasta entonces, sin un segundo DNS no se resolverían nombres | [05-dhcp.md](05-dhcp.md) |
| C-7 | Servidor de copias de seguridad (NAS, 192.168.1.11) en la LAN | **No se virtualiza en el Sprint 2.** La IP .11 queda excluida del DHCP (exclusión .1–.19) | Es un NAS Synology con su propio sistema (DSM), no un servidor que se instale. Las carpetas compartidas y las copias se trabajan en el Sprint 3 | [05-dhcp.md](05-dhcp.md) |

## 2. Registro de incidencias

Se rellena durante la implantación. Cada incidencia que cambie el plan (horas, responsable, recursos o configuración) se anota aquí y en la tarjeta de Trello correspondiente.

| Fecha | Tarea | Incidencia | Imprevisto previsto (plan, apartado E) | Solución aplicada | Efecto en el plan | Quién |
|-------|-------|------------|----------------------------------------|-------------------|-------------------|-------|
| | | | | | | |

## 3. Ajustes de la planificación

| Fecha | Cambio (tarea, semana, horas o responsable) | Motivo |
|-------|---------------------------------------------|--------|
| | | |
