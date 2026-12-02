---
icon: router
---

# A1 Dispositivos reales - con IA :-(

### Análisis técnico de dispositivos físicos de red HP 1810-24 v2 · J9801A

Inspección física y estudio documental del switch. Hemos separado los datos observados de las\
especificaciones del fabricante y de las funciones que no hemos comprobado en\
funcionamiento.

### 1. Inspección física e identificación&#xD;

Fabricante y modelo HP (Hewlett-Packard), 1810-24 v2, J9801A.

Identificación N.º de serie leído en etiqueta: CN47FRRTC5 (último carácter pendiente de\
confirmar). MAC base: C4:34:6B:3B:01:C0. PCB:\
142000000544A, REV:01.

Tipo y finalidad Switch gestionable de capa 2 para conectar equipos de una LAN y separar\
tráfico mediante VLAN.

Dimensiones y peso \[1] 32,99 × 17,3 × 4,39 cm; 1 kg.

Formato Chasis metálico de 1U; rack de 19 pulgadas con soportes, sobremesa o pared.

Estado y antigüedad Desmontado para inspección, sin daños evidentes y sin polvo. Año\
estimado: 2014, no confirmado. Funcionamiento no comprobado.

#### Indicadores y controles&#xD;<br>

**Power**: alimentación. **Fault**: fallo. **Locator**: identificación física. **Link/Act**: enlace y actividad. **Spd**:\
velocidad del puerto. **Reset**: reinicio. **Clear**: borrado de contraseña según procedimiento del\
fabricante; no confundir con restauración de fábrica. No se observa interruptor de encendido.

### 2. Análisis de interfaces y conexiones

Puertos Función y estándar\
1–22: RJ45 10/100 Mbps; 10BASE-T y 100BASE-TX (802.3 / 802.3u).\
23–24: RJ45 10/100/1000 Mbps; 1000BASE-T (802.3ab).\
25–26: SFP 100/1000 Mbps; transceptores compatibles, p. ej. 100BASE-FX o 1000BASE-X.\
Alimentación: IEC C14; 100–127 / 200–240 V AC, 50/60 Hz; máximo 22 W \[1].\
Gestión y otros: Sin puerto dedicado de gestión, consola, USB ni SFP+. Sin PoE. Gestión por la\
red.\
Podemos conectar ordenadores e impresoras mediante cable de cobre Cat 5e/6 (hasta 100 m) y\
otros switches mediante enlaces de cobre Gigabit o fibra con transceptores compatibles.

<img src="../../.gitbook/assets/Pasted image 2026-12-02 09.16.12.png" alt="" height="134" width="660">

Figura 1. Frontal: 1. LED y controles; 2. RJ45 1–22; 3. RJ45 23–24; 4. SFP 25–26.

<img src="../../.gitbook/assets/Pasted image 2026-12-02 09.16.59.png" alt="" height="136" width="660">

Figura 2. Parte posterior desmontada: 1. Identificación; 2. Datos eléctricos; 3. Hueco de la entrada IEC C14.

### 3. Análisis del hardware interno &#xD;<br>

<img src="../../.gitbook/assets/Pasted image 2026-12-02 09.19.14.png" alt="" height="427" width="569">

&#x20;     **Interior**: 1. PCB; 2 y 3. Disipadores; 4. Transformadores Ethernet; 5. Jaulas SFP; 6. Fuente AC-   &#x20;

&#x20;     DC.&#x20;

&#x20;     **Placa y procesador**: la PCB conecta los puertos y circuitos. Los chips principales están bajo los   &#x20;

&#x20;     disipadores; no hemos identificado sus referencias exactas. El ASIC realiza la conmutación de   &#x20;

&#x20;     tramas.&#x20;

&#x20;     **Memoria**: según HP \[1], 128 MB de RAM, 8 MB de flash y 512 KB de búfer. La ubicación física de&#x20;

&#x20;     cada memoria no se ha confirmado.&#x20;



&#x20;     **Refrigeración:** pasiva, sin ventiladores; los disipadores evacuan calor por convección.&#x20;

&#x20;     La fuente interna es única, sin redundancia. Los SFP son extraíbles; la fuente no es&#x20;

&#x20;     intercambiable en caliente.



#### &#x20;    Detalle de la fuente de alimentación&#x20;

&#x20;    &#x20;

<img src="../../.gitbook/assets/Pasted image 2026-12-02 09.22.59.png" alt="" height="560" width="420">

Figura 4. Fuente: 1. Transformador; 2. Condensador; 3. Bobina; 4. Adhesivo blanco de fijación; 5. Disipador.

La fuente convierte corriente alterna en continua para alimentar la placa. Los condensadores filtran\
la tensión, las bobinas participan en el filtrado y el adhesivo blanco, probablemente silicona de grado&#x20;electrónico, inmoviliza componentes. No se ha comprobado su composición exacta.

**Seguridad:** No se deben manipular los componentes de la fuente, incluso desconectada, porque los&#x20;condensadores pueden conservar carga peligrosa.

### 4. Análisis técnico y prestaciones&#xD;

| Parámetro       | Información                                                                                                                                                                  |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Switching \[1]  | <p>12,4 Gbps: suma de velocidades de los<br>puertos en ambos sentidos.</p>                                                                                                  |
| Throughput \[1] | Hasta 9,2 Mpps, según ficha técnica HPE.                                                                                                                                     |
| Forwarding rate | <p>Hasta 9,2 millones de paquetes/s (tramas<br>mínimas; equivalente al throughput<br>expresado en pps).</p>                                                                |
| Tabla MAC \[1]  | 8.000 entradas.                                                                                                                                                              |
| VLAN            | IEEE 802.1Q; máximo de VLAN&#xD; simultáneas pendiente de&#xD; verificación.                                                                                                 |
| Routing         | No aplicable: no realiza&#xD; enrutamiento entre VLAN.&#xD;  PoE No aplicable; 0 W.                                                                                          |
| Gestión         | Interfaz web HTTP/HTTPS; sin consola física                                                                                                                                  |
| Seguridad       | <p>Contraseña de administración, separación<br>mediante VLAN y protección básica frente a<br>tormentas de tráfico. Prestaciones avanzadas<br>pendientes de verificar.</p> |
| Redundancia     | <p>Agregación de enlaces LACP y protección de<br>bucles; compatibilidad exacta con STP/RSTP<br>pendiente de comprobar. Sin fuente<br>redundante.</p>                      |

Las cifras son especificaciones del fabricante, no resultados de pruebas de rendimiento realizadas\
por nosotros.

### 5. Análisis funcional&#xD;

Trabaja en la capa 2 del modelo OSI. Cuando recibe una trama Ethernet, aprende la MAC de origen y&#x20;el puerto asociado. Consulta la MAC de destino en su tabla y, si conoce el puerto, reenvía la trama por&#x20;él.&#x20;

Si el destino es desconocido o es broadcast, la distribuye por los puertos de la misma VLAN que\
permiten el reenvío, excepto el de entrada. Si el destino está en el mismo puerto de entrada, la filtra.

Las VLAN (802.1Q) separan dominios de difusión; LACP permite agrupar enlaces y LLDP facilita el\
descubrimiento de vecinos. Se administra por navegador. Si falla un enlace agregado, los restantes\
pueden mantener la comunicación; si falla el switch, los equipos conectados a él pierden\
conectividad.

### 6. Configuración y administración

No consta que hayamos accedido a la configuración real; describimos el procedimiento previsto,\
no resultados de una prueba. La IP efectiva, firmware, usuarios y tabla MAC quedan pendientes de\
consulta autorizada.

Con el equipo montado y en una red de laboratorio, conectaríamos un ordenador por RJ45 y\
averiguaríamos la IP de gestión mediante DHCP o la documentación de instalación. Se accedería por&#x20;navegador con credenciales autorizadas.&#x20;

Consultaríamos la versión del firmware, estado de interfaces,&#x20;VLAN, configuración IP y tabla MAC si la interfaz lo permite. No publicaríamos contraseñas.&#x20;

Para&#x20;actualizar, descargaríamos el firmware correspondiente al J9801A de HPE, guardaríamos una copia de&#x20;la configuración y seguiríamos las instrucciones del fabricante. No actualizaríamos sin autorización.

### 7. Integración en una infraestructura real&#xD;

Lo instalaríamos como switch de acceso en un aula u oficina pequeña. Conectaríamos ordenadores\
e impresoras a los RJ45 y utilizaríamos los SFP como enlaces hacia el switch de distribución.\
Configuraríamos VLAN 10 para usuarios, VLAN 20 para impresoras y VLAN 30 para gestión; los\
enlaces ascendentes transportarían las VLAN etiquetadas. El router o switch de capa 3 realizaría el\
enrutamiento entre ellas.

<img src="../../.gitbook/assets/Pasted image 2026-12-02 09.33.44.png" alt="" height="233" width="660">

Propuesta de topología: enlace de distribución por SFP; segmentación lógica mediante VLAN.

Sus limitaciones son los 22 puertos de 100 Mbps, ausencia de PoE y antigüedad. Lo sustituiríamos\
por un Aruba Instant On 1930 de 24 puertos Gigabit con PoE+ y uplinks SFP+ si necesitamos\
alimentar puntos de acceso y aumentar la capacidad. Verificaríamos el modelo concreto, soporte y\
requisitos de ventilación antes de comprarlo.

#### Fuentes

Chat Gpt

[https://www.hpe.com/psnow/doc/c04164471](https://www.hpe.com/psnow/doc/c04164471)[](https://www.hpe.com/psnow/doc/c04164471)

Fotografías propias de la inspección inicial de la actividad.
