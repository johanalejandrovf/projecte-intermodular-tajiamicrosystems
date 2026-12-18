# Servicio DHCP de la red interna

## Decisión

| Aspecto | Decisión | Justificación |
|---------|----------|---------------|
| Servidor | **TAJIA-SRV-DOM** (Windows Server 2025, rol DHCP) | En la SA1 ([03-recursos-tic.md](../sprint-1/03-recursos-tic.md)) el servidor de dominio ya se encargaba del DHCP y del DNS. Así, en el Sprint 3 el DHCP queda integrado con el dominio sin moverlo |
| Red atendida | Solo la LAN 192.168.1.0/24 | Los servidores de la DMZ y el firewall llevan IP fija. El servidor está en la misma red que los clientes, así que no hace falta agente de retransmisión DHCP en TAJIA-FW |
| Equipos de la plantilla | **Reservas DHCP** (cada una asociada a la MAC del equipo) | Cada equipo recibe siempre la IP de su departamento de la SA1. Se mantiene el orden «IP = departamento» sin configurar cada equipo a mano |
| Equipos no conocidos | Reciben una IP del rango libre de la SA1 (.70 a .254) | Un equipo nuevo o de sustitución tiene red sin esperar a que se configure, y nunca ocupa una dirección de departamento |

En la SA1 todos los equipos llevaban IP fija. El cambio a DHCP con reservas da **las mismas direcciones** y simplifica el mantenimiento: si cambia la puerta de enlace o el DNS, se cambia en un solo sitio. Queda registrado en [07-seguiment-incidencies.md](07-seguiment-incidencies.md).

## Ámbito

| Parámetro | Valor |
|-----------|-------|
| Nombre | `LAN-TAJIA` |
| Red | 192.168.1.0 / 255.255.255.0 |
| Intervalo del ámbito | 192.168.1.1 – 192.168.1.254 |
| Exclusión 1 | 192.168.1.1 – 192.168.1.19 (firewall y servidores internos, IP fija) |
| Exclusión 2 | 192.168.1.20 – 192.168.1.69 (rangos de departamento: solo se entregan por reserva) |
| Direcciones que reparte de forma dinámica | 192.168.1.70 – 192.168.1.254 |
| Duración de la concesión | 8 días |

Las exclusiones siguen el reparto de la SA1 ([04-adrecament-ip.md](../sprint-1/bloc-2/04-adrecament-ip.md)): de la .1 a la .19 es infraestructura, de la .20 a la .69 son los rangos de departamento y de la .70 a la .254 es el espacio libre para crecer. El servidor DHCP de Windows entrega las reservas aunque estén dentro de un intervalo excluido, así que los equipos de la plantilla reciben su dirección de departamento y un equipo desconocido nunca puede quitársela.

## Opciones del ámbito

| Opción | Código | Valor | Motivo |
|--------|--------|-------|--------|
| Enrutador (puerta de enlace) | 003 | 192.168.1.1 | Interfaz LAN de TAJIA-FW |
| Servidores DNS | 006 | 192.168.1.10, 8.8.8.8 | El 192.168.1.10 es el DNS de la SA1. El 8.8.8.8 es **temporal** hasta que el Sprint 3 instale el DNS en TAJIA-SRV-DOM, y después se quitará |

## Reservas

### Entorno virtual (Sprint 2)

| Equipo | MAC | IP reservada |
|--------|-----|--------------|
| TAJIA-GES-01 | 08-00-27-00-01-30 | 192.168.1.30 |
| TAJIA-IMPL-01 | 08-00-27-00-01-60 | 192.168.1.60 |

### Empresa real (se completarán las MAC durante la implantación física)

| Rango | Equipos | IP reservadas |
|-------|---------|---------------|
| Dirección | TAJIA-DIR-01 y 02 | .20 – .21 |
| Gestión | TAJIA-GES-01 a 04 + TAJIA-IMP-GES | .30 – .33 y .39 |
| Taller | TAJIA-TAL-01 a 06 + TAJIA-IMP-TAL | .40 – .45 y .49 |
| Desarrollo web | TAJIA-WEB-01 a 04 | .50 – .53 |
| Implantación | TAJIA-IMPL-01 a 08 | .60 – .67 |

## Configuración (tarea 8)

Se hace con el entorno gráfico de TAJIA-SRV-DOM.

### 1. Instalar el rol

*Administrador del servidor → Administrar → Agregar roles y características*. Se marca **Servidor DHCP**, se aceptan las herramientas de administración que propone y se instala. Al terminar, en la bandera de notificaciones se pulsa **Completar configuración de DHCP**.

### 2. Crear el ámbito

*Herramientas → DHCP →* se despliega el servidor *→* clic derecho en **IPv4 → Ámbito nuevo**. En el asistente:

| Pantalla del asistente | Valor |
|------------------------|-------|
| Nombre | `LAN-TAJIA` |
| Intervalo de direcciones | Inicio 192.168.1.1, fin 192.168.1.254, longitud 24 (máscara 255.255.255.0) |
| Exclusiones | Se agregan 192.168.1.1 – 192.168.1.19 y 192.168.1.20 – 192.168.1.69 |
| Duración de la concesión | 8 días |
| Configurar opciones DHCP | *Sí, deseo configurar estas opciones ahora* |
| Enrutador (puerta de enlace) | 192.168.1.1 |
| Servidores DNS | 192.168.1.10 y 8.8.8.8. El asistente avisa de que 192.168.1.10 no responde como DNS, porque aún no está instalado: se agrega igualmente |
| Servidores WINS | Se deja vacío |
| Activar ámbito | *Sí, deseo activar este ámbito ahora* |

### 3. Reservas

Dentro del ámbito, clic derecho en **Reservas → Reserva nueva**, una vez por cliente. La MAC se escribe sin guiones:

| Nombre de reserva | Dirección IP | Dirección MAC | Descripción |
|-------------------|--------------|---------------|-------------|
| TAJIA-GES-01 | 192.168.1.30 | 080027000130 | Gestión |
| TAJIA-IMPL-01 | 192.168.1.60 | 080027000160 | Implantación |

### 4. Comprobación en el servidor

En la consola DHCP, dentro del ámbito: **Conjunto de direcciones** muestra el intervalo y las exclusiones, **Reservas** las dos reservas, y **Concesiones de direcciones** los clientes que ya han recibido IP.

### 5. Comprobación en el cliente

En el cliente se abre el símbolo del sistema y se ejecuta `ipconfig /release` y `ipconfig /renew`, y después `ipconfig /all` para ver la IP, la puerta de enlace, el DNS y el *Servidor DHCP: 192.168.1.10*.

**Nota para el Sprint 3:** mientras TAJIA-SRV-DOM esté en grupo de trabajo, el DHCP funciona sin autorizar. Al promoverlo a controlador de dominio habrá que **autorizarlo en Active Directory** y quitar el 8.8.8.8 de la opción 006.

## Precaución

El servidor DHCP solo debe ver la red interna `LAN-TAJIA`. Si se conectara al aula en modo puente, daría direcciones a los equipos de los compañeros (riesgo R-4 del plan).

## Capturas a añadir

En `img/sprint-2/`, cada una con su explicación:

- `dhcp-ambito.png`: consola DHCP con el ámbito, las exclusiones y las opciones.
- `dhcp-reservas.png`: lista de reservas.
- `dhcp-cliente.png`: `ipconfig /all` de TAJIA-GES-01 con la IP 192.168.1.30 concedida por 192.168.1.10.
