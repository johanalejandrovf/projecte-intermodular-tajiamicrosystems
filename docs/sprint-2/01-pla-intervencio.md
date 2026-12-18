# Plan de intervención – Sprint 2: Implantación de la infraestructura

Este documento planifica cómo vamos a montar, en un entorno virtual, la infraestructura diseñada en el Sprint 1 (SA1) para **Tajia Microsystems S.L.**: qué haremos cada semana, con qué recursos, quién se encarga, qué permisos necesitamos, qué riesgos hay y qué haremos si algo sale mal.

| Dato | Valor |
|------|-------|
| Duración | 5 semanas (2 nov – 4 dic 2026), 10 horas |
| Equipo | Johan Alejandro Vallejo Figueroa, Álvaro Murillo Baraza, Juanjo Silvestre Sarrió |
| Tablero de Trello | https://trello.com/b/hIUOfHmW |
| Documentos relacionados | [02 – Máquinas virtuales](02-maquines-virtuals.md) · [03 – Configuración de red](03-configuracio-xarxa.md) · [04 – Servidor de comunicaciones](04-servidor-comunicacions.md) · [05 – DHCP](05-dhcp.md) · [07 – Seguimiento e incidencias](07-seguiment-incidencies.md) |

---

## A. Planificación temporal de las actividades (RA3.a)

Las tareas son las mismas que las tarjetas del tablero de Trello del Sprint 2, con el mismo número, la misma estimación y la misma semana.

### Tabla de planificación

| Nº | Tarea | Depende de | Tiempo | Semana | Responsable | Colaboradores |
|----|-------|------------|--------|--------|-------------|---------------|
| 1 | Creación y distribución de las máquinas virtuales | — | 1 h | S1 (2–6 nov) | Juanjo | Álvaro |
| 2 | Instalación de los sistemas operativos de clientes y servidores | 1 | 1,5 h | S2 (9–13 nov) | Juanjo | Álvaro |
| 3 | Configuración de los nombres de máquina y del direccionamiento IP | 2 | 1 h | S2 (9–13 nov) | Álvaro | Juanjo |
| 4 | Instalación y configuración del servidor de comunicaciones | 3 | 1,5 h | S3 (16–20 nov) | Álvaro | Johan |
| 5 | Configuración de la red interna | 3, 4 | 1 h | S4 (23–27 nov) | Juanjo | Johan |
| 6 | Creación y configuración de la DMZ | 4 | 1,5 h | S4 (23–27 nov) | Álvaro | Juanjo |
| 7 | Configuración del enrutamiento entre redes | 4, 5, 6 | 1 h | S5 (30 nov – 4 dic) | Álvaro | Johan |
| 8 | Instalación y configuración del servicio DHCP | 5 | 1 h | S5 (30 nov – 4 dic) | Juanjo | Álvaro |
| 9 | Pruebas de conectividad | 7, 8 | 0,5 h | S5 (30 nov – 4 dic) | Johan | Juanjo, Álvaro |
| | **Total** | | **10 h** | | | |

Cada tarea incluye documentar lo que se hace en el fichero Markdown que le corresponde. El responsable hace el commit de su parte para que se vea la aportación de cada uno. Johan no tiene ninguna máquina a su cargo: en las tareas en las que colabora, documenta y comprueba los resultados, pero no crea ni configura máquinas virtuales.

### Orden de ejecución y dependencias

```mermaid
flowchart LR
    T1[1. Crear VM] --> T2[2. Instalar SO]
    T2 --> T3[3. Nombres e IP]
    T3 --> T4[4. Servidor de comunicaciones]
    T3 --> T5[5. Red interna]
    T4 --> T5
    T4 --> T6[6. DMZ]
    T4 --> T7[7. Enrutamiento]
    T5 --> T7
    T6 --> T7
    T5 --> T8[8. DHCP]
    T7 --> T9[9. Pruebas]
    T8 --> T9
```

- **Camino crítico:** 1 → 2 → 3 → 4 → 6 → 7 → 9. Si se retrasa el servidor de comunicaciones (tarea 4), se retrasa todo lo demás. Por eso ocupa una semana entera para él solo.
- **Tareas que se pueden hacer en paralelo:** la 5 y la 6 (semana 4) y la 7 y la 8 (semana 5), porque las hacen personas distintas en máquinas distintas.

### Distribución por semanas

| Semana | Tareas | Horas | Qué tiene que estar terminado al final |
|--------|--------|-------|----------------------------------------|
| S1 (2–6 nov) | 1 | 1 h | Las 5 VM creadas con sus recursos y adaptadores de red |
| S2 (9–13 nov) | 2, 3 | 2,5 h | Sistemas instalados, con su nombre y su IP fija los que la llevan |
| S3 (16–20 nov) | 4 | 1,5 h | TAJIA-FW con sus tres interfaces y NAT hacia Internet |
| S4 (23–27 nov) | 5, 6 | 2,5 h | Clientes en la red interna y servidor web en la DMZ |
| S5 (30 nov – 4 dic) | 7, 8, 9 | 2,5 h | Enrutamiento y filtrado, DHCP funcionando y pruebas básicas hechas |

Las semanas 1 y 3 tienen menos carga a propósito. El tiempo que sobra lo usamos como **margen para imprevistos** (apartado E) y para redactar este plan y el documento de máquinas virtuales.

---

## B. Recursos y logística (RA3.b y RA3.f)

### Ordenadores anfitriones

Álvaro y Juanjo construyen sus máquinas en su ordenador del aula. Johan no construye ni gestiona ninguna máquina. 

| Anfitrión | Usuario | Máquinas que construye | RAM que necesitan sus VM | Disco que necesitan sus VM (máximo) |
|-----------|---------|------------------------|--------------------------|-------------------------------------|
| PC-A | Álvaro | TAJIA-FW, TAJIA-SRV-WEB | 2 GB | 25 GB |
| PC-B | Juanjo | TAJIA-SRV-DOM, TAJIA-GES-01, TAJIA-IMPL-01 | 12 GB | 188 GB |

### Imágenes de instalación

| Sistema | Para | Origen | Licencia |
|---------|------|--------|----------|
| Ubuntu Server 24.04 LTS | TAJIA-FW, TAJIA-SRV-WEB | ubuntu.com (web oficial) | Gratuita |
| Windows Server 2025 | TAJIA-SRV-DOM | Microsoft Evaluation Center | Evaluación de 180 días |
| Windows 11 Pro | TAJIA-GES-01, TAJIA-IMPL-01 | Web oficial de Microsoft | Licencia educativa del centro, si la hay; si no, sin activar (solo para pruebas) |

Las ISO se descargan solo de las webs oficiales. Antes de usarlas comprobamos su suma **SHA-256**. **No se suben al repositorio.**

### Software y herramientas

| Herramienta | Uso |
|-------------|-----|
| Oracle VirtualBox 7.x | Crear y ejecutar las VM. Es necesario el 7 para que Windows 11 tenga TPM 2.0 y arranque seguro |
| ufw (incluido en Ubuntu) | Enrutamiento, NAT y filtrado en TAJIA-FW |
| Apache 2 | Página de prueba en el servidor web de la DMZ |
| Rol DHCP de Windows Server | Servicio DHCP de la red interna |
| Git, GitHub y Trello | Documentación y organización del trabajo |
| Memoria USB o disco externo | Mover los `.ova` exportados hasta PC-B |

### Máquinas virtuales

Se montan cinco VM: TAJIA-FW, TAJIA-SRV-WEB, TAJIA-SRV-DOM, TAJIA-GES-01 y TAJIA-IMPL-01. Su sistema, sus recursos, su red y su IP están en [02-maquines-virtuals.md](02-maquines-virtuals.md).

**Por qué estas cinco:** son el mínimo que representa todo el diseño de la SA1. Hay un servidor de comunicaciones que separa las tres zonas, un servidor público en la DMZ, el servidor interno que dará el DHCP (y en el Sprint 3, el dominio) y dos clientes de departamentos distintos, para comprobar que reciben su IP de departamento. El servidor de correo (172.16.0.11) y el resto de clientes no se virtualizan en este sprint (ver cambios en [07-seguiment-incidencies.md](07-seguiment-incidencies.md)).

### Comunicación entre las máquinas virtuales

| Red de la SA1 | Cómo se monta en VirtualBox | Nombre |
|---------------|-----------------------------|--------|
| WAN 10.0.2.0/24 | Adaptador **NAT** de TAJIA-FW (VirtualBox da 10.0.2.15 y la puerta de enlace 10.0.2.2, que son justo las direcciones de la SA1) | — |
| LAN 192.168.1.0/24 | **Red interna** | `LAN-TAJIA` |
| DMZ 172.16.0.0/24 | **Red interna** | `DMZ-TAJIA` |

Las redes internas de VirtualBox **solo funcionan dentro de un mismo ordenador**: una VM de PC-A no ve a una de PC-B aunque las dos usen `LAN-TAJIA`. Por eso:

1. **Semanas 1 a 3, construcción por separado:** cada uno instala y configura sus VM en su PC. Las pruebas de esas semanas son dentro de cada máquina (IP, nombre, servicios).
2. **Semana 4, integración:** Álvaro exporta sus VM como `.ova` (*Archivo → Exportar servicio virtualizado*) y Juanjo las importa en PC-B, conservando las direcciones MAC. Desde ese momento, las cinco VM comparten `LAN-TAJIA` y `DMZ-TAJIA` en el mismo anfitrión.
3. **No usamos el modo «adaptador puente»** para unir ordenadores. Conectaría nuestro DHCP a la red del aula y daría direcciones a los equipos de los compañeros (ver apartados C y D).

### Asignación de responsables

| Persona | Rol en el sprint | Tareas como responsable | Máquinas a su cargo | Documentos que redacta |
|---------|------------------|-------------------------|---------------------|------------------------|
| Johan | Responsable de pruebas, documentación y seguimiento (Trello) | 9 | Ninguna | 01 (A, E), 02, 07 |
| Álvaro | Responsable técnico de red: servidor de comunicaciones y DMZ | 3, 4, 6, 7 | TAJIA-FW, TAJIA-SRV-WEB | 01 (B), 03, 04 |
| Juanjo | Responsable de servidores internos y clientes | 1, 2, 5, 8 | TAJIA-SRV-DOM, TAJIA-GES-01, TAJIA-IMPL-01 | 01 (C, D), 05 |

---

## C. Permisos y autorizaciones (RA3.c)

| Actividad | ¿Necesita autorización? | ¿Quién la concede? | Justificación |
|-----------|-------------------------|--------------------|---------------|
| Instalar VirtualBox en los PC del aula | Sí, si no está instalado | Profesorado o coordinador TIC del centro | Hace falta ser administrador del equipo y el centro controla qué software se instala |
| Usar licencias de Windows (Server y 11 Pro) | Sí, para usar las licencias educativas | Profesorado (programa de licencias del centro) | Si el centro no tiene licencias, usamos versiones de evaluación, que Microsoft permite usar gratis para pruebas |
| Descargar ISO grandes (5–6 GB) desde la red del centro | Sí, consultarlo | Profesorado | Puede saturar la conexión del aula. Si no se autoriza, las descargamos en casa |
| Guardar VM en el disco del PC del aula | Sí | Profesorado | Hay que saber qué partición no se borra al reiniciar o restaurar los equipos |
| Activar la virtualización en la BIOS | Sí, si está desactivada | Profesorado o coordinador TIC | La BIOS puede tener contraseña y es configuración del centro |
| Poner un adaptador en modo puente | **Sí, y no lo vamos a hacer** | Profesorado | Expondría el servidor DHCP y el router a la red del centro |
| Usar USB o disco externo para mover las `.ova` | Según las normas del aula | Profesorado | Algunos centros limitan los dispositivos externos |

**No necesitan autorización:** instalar los sistemas dentro de las VM y crear las redes internas y el NAT de VirtualBox, porque no tocan el ordenador ni la red del aula. Tampoco el repositorio de GitHub ni el tablero de Trello, a los que el profesorado ya tiene acceso desde la SA1.

**Resumen:** antes de la semana 1 pediremos al profesorado, de una sola vez, confirmación de cuatro cosas: que VirtualBox 7 está instalado, que la virtualización está activada en la BIOS, en qué carpeta podemos guardar las VM sin que se borren, y si hay licencias educativas de Windows.

---

## D. Riesgos y medidas preventivas (RA3.d y RA3.e)

| Nº | Riesgo | Actividad que lo provoca | Posibles consecuencias | Medidas preventivas | Normas del aula y medios de protección o recuperación |
|----|--------|--------------------------|------------------------|---------------------|-------------------------------------------------------|
| R-1 | Trabajo prolongado delante de la pantalla | Todas, sobre todo las instalaciones (tareas 2 y 4) | Fatiga visual, dolor de cuello y espalda, cansancio que lleva a cometer errores | Pausa de 5 min cada hora, regla 20-20-20 (cada 20 min mirar a 6 m durante 20 s), pantalla a la altura de los ojos y a un brazo de distancia, silla regulada | Normas de ergonomía del aula. Aprovechar las esperas de las instalaciones para levantarse |
| R-2 | Contacto eléctrico o golpes | Solo si se manipulan equipos: conectar discos externos o mover un PC | Descarga eléctrica, daños en el equipo, caída de material | No abrir ni mover equipos encendidos, no tocar regletas ni cables con las manos mojadas, no hacer conexiones en cadena, avisar al profesorado si hay un cable dañado | Solo el profesorado manipula el interior de los PC. Regletas con interruptor y toma de tierra |
| R-3 | Pérdida de información o de máquinas virtuales | Tareas 1–8: restauración del PC del aula, disco lleno, borrado accidental, configuración que deja la VM sin arrancar | Repetir horas de trabajo, no llegar a la entrega | Instantánea (*snapshot*) antes de cada cambio importante, exportar `.ova` cada semana a un USB o disco externo, guardar la documentación en GitHub en cada sesión | Guardar las VM solo en la carpeta autorizada (apartado C). Medio de recuperación: instantáneas, `.ova` y repositorio |
| R-4 | Cambios de configuración que afecten a otros equipos o redes | Tareas 4, 5 y 8: un DHCP o un router conectados por error a la red del aula | Compañeros que reciben una IP equivocada y se quedan sin red. Conflictos de IP | Usar **solo** NAT y redes internas (`LAN-TAJIA`, `DMZ-TAJIA`), **nunca** adaptador puente, y revisar los adaptadores antes de arrancar el servicio DHCP | No tocar la configuración de red del sistema anfitrión. Si se nota un problema en el aula, apagar la VM y avisar |
| R-5 | Saturación del anfitrión | Tarea 5 en adelante: las 5 VM encendidas en PC-B | El PC se bloquea, se corrompe un disco virtual | No dar a las VM más del 75 % de la RAM del anfitrión y apagar las VM que no se estén usando | Apagar las VM de forma ordenada (no «desconectar»). Recuperación: instantáneas |
| R-6 | Software malicioso en imágenes o programas | Tarea 2: ISO de webs no oficiales | Infectar las VM o el equipo del aula | Descargar solo de webs oficiales y comprobar el SHA-256 | Prohibido instalar software no autorizado en los PC del aula |
| R-7 | Publicar datos sensibles | Documentación y commits | Contraseñas o datos personales a la vista en GitHub | No escribir contraseñas en el repositorio (en las capturas se tapan) y no subir ISO ni discos de VM (`.iso`, `.vdi`, `.vmdk` y `.ova`) | Revisar qué archivos se van a subir antes de cada commit |

---

## E. Previsión de imprevistos y soluciones (RA3.g y RA3.h)

| Nº | Imprevisto | Consecuencias posibles | Solución o alternativa con los recursos disponibles |
|----|------------|------------------------|-----------------------------------------------------|
| I-1 | **RAM insuficiente** en PC-B (menos de 16 GB) | No se pueden encender las 5 VM a la vez, o el PC va muy lento | 1) Bajar a 3 GB las VM de Windows 11 y a 768 MB las de Ubuntu. 2) Encender solo lo necesario para cada prueba: TAJIA-FW + TAJIA-SRV-DOM + un cliente (9 GB) para DHCP y red interna, y TAJIA-FW + TAJIA-SRV-WEB + un cliente (6 GB) para la DMZ. 3) Como último recurso, cambiar TAJIA-IMPL-01 por un cliente ligero (Lubuntu), dejándolo anotado en el documento 07 |
| I-2 | **Espacio en disco insuficiente** | No se puede crear o importar una VM, o una VM se detiene al llenarse el disco | Discos de tamaño **dinámico**, borrar instantáneas antiguas, guardar las `.ova` en el disco externo y no en el PC, y borrar las ISO del PC después de instalar |
| I-3 | **Windows 11 no se deja instalar** («Este equipo no cumple los requisitos») | Retraso de la tarea 2 | En VirtualBox 7: activar EFI, arranque seguro y TPM 2.0, con 4 GB de RAM y 2 CPU como mínimo. Si aun así falla, instalar Windows 11 con la opción de requisitos del instalador para entornos de prueba y documentarlo |
| I-4 | **Una VM no arranca** después de un cambio o de importarla | Se pierde el trabajo de esa máquina | Volver a la última instantánea o volver a importar la última `.ova`. Si es al importar, comprobar que está activada la opción de conservar las MAC y que los adaptadores siguen en `LAN-TAJIA` / `DMZ-TAJIA` |
| I-5 | **Las interfaces de TAJIA-FW salen en otro orden** (`enp0s8` y `enp0s9` cambiadas) | La LAN acaba en la DMZ y viceversa, y no hay conectividad | Comprobar con `ip link` qué MAC tiene cada interfaz y compararla con la tabla del documento 02 (las MAC son fijas) |
| I-6 | **El PC del aula se restaura** y se borran las VM | Se pierde todo lo hecho desde la última copia | Volver a importar la última `.ova` semanal del USB o disco externo. Por eso se exporta cada semana (R-3) |
| I-7 | **Falta un miembro del equipo** una o más sesiones | Sus tareas se retrasan | Cada tarea tiene un colaborador que conoce el trabajo y puede seguir con él usando la `.ova` y la documentación del repositorio |

Si ocurre alguno de estos imprevistos, se anota en [07-seguiment-incidencies.md](07-seguiment-incidencies.md) con la fecha, la solución aplicada y el cambio que provoca en el plan.

---

## F. Documentación de la intervención (RA3.i)

| Documento | Contenido |
|-----------|-----------|
| [01-pla-intervencio.md](01-pla-intervencio.md) | Este plan: planificación, recursos, permisos, riesgos e imprevistos |
| [02-maquines-virtuals.md](02-maquines-virtuals.md) | Ficha de cada VM: sistema, RAM, CPU, disco, adaptadores y MAC |
| [03-configuracio-xarxa.md](03-configuracio-xarxa.md) | Redes LAN, DMZ y WAN, tabla de direccionamiento del entorno virtual y diagrama |
| [04-servidor-comunicacions.md](04-servidor-comunicacions.md) | Configuración de TAJIA-FW: interfaces, enrutamiento, NAT y reglas de filtrado |
| [05-dhcp.md](05-dhcp.md) | Ámbito, exclusiones, opciones y reservas del DHCP |
| [07-seguiment-incidencies.md](07-seguiment-incidencies.md) | Cambios respecto a la SA1 y registro de incidencias que afectan al plan |
