# Subsistema de Lectura de Teclado Hexadecimal

---

## Descripción General
El subsistema de lectura del teclado tiene como función capturar de forma confiable el valor de cada tecla presionada en un teclado mecánico hexadecimal de formato 4×4, entregando al resto del sistema una señal de dato válido (`key_valid`) y el código de la tecla (`key_code`) estrictamente sincronizados al reloj interno de 27 MHz.

El teclado hexadecimal está organizado en un arreglo matricial de 4 filas por 4 columnas. Cuando el usuario presiona una tecla, se cierra el contacto eléctrico en la intersección de una fila y una columna específicas. Para identificar qué tecla fue presionada, el subsistema implementa la técnica de barrido de columnas con contador de anillo: se activa una columna a la vez de forma cíclica (llevando esa columna a nivel bajo) y se muestrea el estado de las cuatro filas. Si alguna fila muestra nivel bajo durante el barrido de una columna dada, se deduce el par fila-columna que identifica unívocamente la tecla.

---

## 2. Definición del problema

El proyecto solicita implementar un sistema digital sincrónico en HDL capaz de leer dos números desde un teclado hexadecimal, realizar una suma aritmética y mostrar la información en displays de 7 segmentos.

Dentro de ese sistema, este repositorio desarrolla el subsistema de lectura del teclado. El teclado es un dispositivo externo y mecánico, por lo que sus señales presentan dos problemas principales:

1. Las entradas llegan de forma asincrónica respecto al reloj de la FPGA.
2. Las teclas pueden producir rebotes mecánicos al presionarse o soltarse.

Por esta razón, el diseño debe incluir sincronización, eliminación de rebote, escaneo de columnas, decodificación de filas/columnas y generación de una señal que indique cuándo una tecla válida fue detectada.

---

## 3. Objetivos del subsistema

### Objetivo general

Diseñar un subsistema digital sincrónico capaz de leer un teclado hexadecimal 4x4 y entregar el código de la tecla presionada de forma estable y válida.

### Objetivos específicos

- Escanear las cuatro columnas del teclado matricial.
- Leer las cuatro filas del teclado.
- Sincronizar las señales externas con el reloj de 27 MHz.
- Eliminar rebotes mecánicos de las señales de entrada.
- Decodificar la combinación fila-columna en un código hexadecimal.
- Generar una señal `key_valid` cuando una tecla nueva sea detectada.
- Validar el funcionamiento mediante un testbench en SystemVerilog.

---

## 4. Estructura del repositorio

```text
.
├── src/
│   ├── teclado_hex.sv
│   ├── escaner_teclado.sv
│   ├── sincronizador.sv
│   ├── antirrebote.sv
│   ├── decodificador_teclado.sv
│   └── generador_tick.sv
│
├── sim/
│   └── tb_teclado_hex.sv
│
├── build/
│   └── archivos generados por simulación
│
└── README.md
```
---

## 5. Descripción general del funcionamiento

El subsistema de lectura del teclado hexadecimal se encarga de detectar la tecla presionada, eliminar rebotes mecánicos, sincronizar las señales externas con el reloj de la FPGA y entregar un código hexadecimal válido al sistema principal.

El funcionamiento general se basa en un barrido secuencial de columnas. En cada instante se activa una columna del teclado y se observan las filas. Si una tecla está presionada, la combinación entre la columna activa y la fila detectada permite identificar cuál fue la tecla seleccionada.

### Tabla de funcionamiento de submódulos

| Módulo | Función |
|---|---|
| `generador_tick` | Divide el reloj principal de 27 MHz para generar un pulso de habilitación (`scan_tick`) que controla la velocidad de barrido del teclado. |
| `escaner_teclado` | Realiza el barrido secuencial de las 4 columnas del teclado, activando una columna distinta en cada pulso. |
| `sincronizador` | Sincroniza las señales de fila provenientes del teclado con el reloj interno de la FPGA para evitar metaestabilidad. |
| `antirrebote` | Filtra los rebotes mecánicos de las teclas y solo acepta cambios cuando la señal permanece estable por un tiempo definido. |
| `decodificador_teclado` | Convierte la combinación fila-columna detectada en un código hexadecimal de 4 bits correspondiente a la tecla presionada. |
| `teclado_hex` | Integra todos los módulos anteriores y genera las señales finales `key_valid` y `key_code` para el sistema de control. |


---

## 6. Diagrama de bloques del subsistema

```mermaid
flowchart LR

    CLK[Clock 27 MHz]
    RST[Reset]

    TICK[Generador de Tick]
    SCAN[Escáner de Teclado]
    TECLADO[Teclado Hexadecimal 4x4]
    SYNC[Sincronizador]
    DEB[Antirrebote]
    DEC[Decodificador de Teclado]
    TOP[teclado_hex]

    OUT1[key_valid - Tecla válida]
    OUT2[key_code - Código hexadecimal]

    CLK --> TICK
    RST --> TICK

    TICK -->|scan_tick| SCAN
    CLK --> SCAN
    RST --> SCAN

    SCAN -->|cols 4 bits| TECLADO
    TECLADO -->|rows_async 4 bits| SYNC

    CLK --> SYNC
    RST --> SYNC

    SYNC -->|rows_sync| DEB

    CLK --> DEB
    RST --> DEB

    DEB -->|rows_clean| DEC
    SCAN -->|col_idx| DEC

    DEC -->|key_found_raw| TOP
    DEC -->|key_code_raw| TOP

    CLK --> TOP
    RST --> TOP
    TICK -->|scan_tick| TOP

    TOP --> OUT1
    TOP --> OUT2

    %% Estilos por colores
    classDef entrada fill:#D6EAF8,stroke:#1B4F72,stroke-width:2px,color:#000;
    classDef proceso fill:#D5F5E3,stroke:#145A32,stroke-width:2px,color:#000;
    classDef hardware fill:#FCF3CF,stroke:#7D6608,stroke-width:2px,color:#000;
    classDef salida fill:#FADBD8,stroke:#922B21,stroke-width:2px,color:#000;

    class CLK,RST entrada;
    class TICK,SCAN,SYNC,DEB,DEC,TOP proceso;
    class TECLADO hardware;
    class OUT1,OUT2 salida;
```


---

## 7. Descripción de módulos

### 7.1. generador_tick.sv

Este módulo genera un pulso de un ciclo de reloj cada cierta cantidad de ciclos. Se utiliza para obtener una base de tiempo más lenta a partir del reloj principal de 27 MHz.

Parámetro configurable:
| Parámetro | Valor por defecto | Descripción |
| :--- | :--- | :--- |
| **`DIV`** | 27000 | Divisor de frecuencia. Con CLK = 27 MHz → tick cada 1 ms |

#### Frecuencia de barrido resultante:

$$f_{tick} = \frac{f_{CLK}}{DIV} = \frac{27\,000\,000}{27\,000} = 1\,000 \text{ Hz}$$

#### Con cuatro columnas, cada columna se activa durante:

$$T_{col} = \frac{1}{f_{tick}} = 1 \text{ ms}$$

Este pulso permite realizar el escaneo del teclado a una velocidad adecuada, evitando cambios demasiado rápidos que puedan afectar la detección de teclas.

---

### 7.2. escaner_teclado.sv

Implementa el contador de anillo que determina qué columna del teclado se encuentra activa en cada momento. El contador `col_idx` (2 bits) se incrementa en cada pulso `scan_tick`, ciclando entre 0 y 3.

#### Codificación de columnas activas  
*(Lógica negada — activo en bajo)*

| `col_idx` | `cols[3:0]` | Columna activa |
|---|---|---|
| **0** | `4'b1110` | Columna 0 |
| **1** | `4'b1101` | Columna 1 |
| **2** | `4'b1011` | Columna 2 |
| **3** | `4'b0111` | Columna 3 |

La señal `cols` se conecta directamente a los pines físicos de columna del teclado.

> El patrón de un solo cero rotando corresponde a un contador de anillo implementado mediante decodificación, lo que garantiza que en todo momento exactamente una columna permanezca activa.
---

### 7.3. sincronizador.sv

Las señales de fila (`rows_async`) provienen del exterior de la FPGA y son por naturaleza asincrónicas respecto al reloj interno. Muestrear directamente una señal asincrónica puede provocar metaestabilidad en los flip-flops de entrada, llevando al sistema a estados indeterminados.

El sincronizador implementa la solución estándar: dos registros en cascada (doble flip-flop), que permiten que cualquier evento metaestable se resuelva antes de que la señal sea consumida por la lógica downstream. Con un reloj de 27 MHz, el tiempo de resolución disponible entre etapas es:

$$T_{resolución} = \frac{1}{f_{CLK}} = 37.04 \text{ ns}$$

Este tiempo es suficiente para que la probabilidad de fallo por metaestabilidad sea despreciable en aplicaciones de baja frecuencia como la lectura de teclado.

---

### 7.4. antirrebote.sv

Cuando una tecla mecánica es presionada o liberada, los contactos rebotan eléctricamente durante un tiempo típico de entre 5 ms y 20 ms, generando transiciones espurias que el sincronizador no puede filtrar (pues estas señales son perfectamente estables — simplemente son incorrectas).

El módulo `antirrebote` implementa un filtro de estabilidad por contador independiente por bit: una señal de entrada solo se propaga a la salida cuando ha permanecido estable (sin cambiar) durante `COUNT_MAX` ciclos consecutivos de reloj. Si se detecta cualquier cambio, el contador se reinicia, por lo que este elimina los rebotes mecánicos producidos cuando una tecla se presiona o se libera.

Cuando una tecla cambia de estado, la señal puede oscilar varias veces antes de estabilizarse. El módulo compara la entrada actual con una muestra anterior y espera que la señal permanezca estable durante una cantidad determinada de ciclos.

Parámetros principales:

    parameter int WIDTH = 4
    parameter int COUNT_MAX = 135000

Con reloj de 27 MHz:

    135000 / 27 MHz = 5 ms

Por lo tanto, la señal debe mantenerse estable durante aproximadamente 5 ms antes de ser aceptada como válida.

---

### 8.5. decodificador_teclado.sv

Este módulo convierte la combinación entre la fila detectada y la columna activa en un código hexadecimal de 4 bits.

Mapa utilizado:

            COL0   COL1   COL2   COL3
    ROW0      1      2      3      A
    ROW1      4      5      6      B
    ROW2      7      8      9      C
    ROW3      *      0      #      D

Codificación especial:

    * → E
    # → F

Esto permite representar todas las teclas del teclado hexadecimal dentro de un bus de 4 bits.

---

### 8.6. teclado_hex.sv

Este es el módulo principal del subsistema, encargado de integrar todos los bloques anteriores:

- generador_tick
- escaner_teclado
- sincronizador
- antirrebote
- decodificador_teclado

Sus salidas principales son:

    output logic       key_valid
    output logic [3:0] key_code

La señal key_valid se activa durante un ciclo cuando se detecta una nueva tecla válida.

La señal key_code contiene el valor hexadecimal correspondiente a la tecla presionada.

Este módulo evita detecciones repetidas de una misma tecla y entrega una salida limpia y lista para ser utilizada por el subsistema de control.

---

## 9. Verificación funcional del subsistema

La verificación del subsistema se realizó mediante el archivo tb_teclado_hex.sv. Este testbench permite comprobar que el módulo teclado_hex detecta correctamente las 16 teclas del teclado hexadecimal.

El banco de pruebas simula el reloj principal, el reset inicial, el barrido de columnas y la presión de cada tecla. Para cada caso, se compara el código obtenido en key_code con el código esperado.

---

### 9.1. Objetivo del testbench

El objetivo principal del testbench es comprobar que:

- El escaneo de columnas funciona correctamente.
- Las filas del teclado son leídas de forma correcta.
- El decodificador entrega el valor hexadecimal esperado.
- La señal key_valid se activa cuando se detecta una tecla válida.
- Todas las teclas del teclado hexadecimal pueden ser reconocidas.

---

### 9.2. Señales observadas en la simulación

Durante la simulación se recomienda observar las siguientes señales:

    clk
    rst
    scan_tick
    rows_async
    cols
    key_valid
    key_code

Estas señales permiten analizar el recorrido completo desde la entrada simulada del teclado hasta la salida final del código hexadecimal.

---

### 9.3. Resultado esperado en consola

Al ejecutar el testbench, se espera que todas las pruebas pasen correctamente. La salida esperada es similar a la siguiente:

    OK tecla 1 detectada correctamente: 1
    OK tecla 2 detectada correctamente: 2
    OK tecla 3 detectada correctamente: 3
    OK tecla A detectada correctamente: a
    OK tecla 4 detectada correctamente: 4
    OK tecla 5 detectada correctamente: 5
    OK tecla 6 detectada correctamente: 6
    OK tecla B detectada correctamente: b
    OK tecla 7 detectada correctamente: 7
    OK tecla 8 detectada correctamente: 8
    OK tecla 9 detectada correctamente: 9
    OK tecla C detectada correctamente: c
    OK tecla * detectada correctamente: e
    OK tecla 0 detectada correctamente: 0
    OK tecla # detectada correctamente: f
    OK tecla D detectada correctamente: d

    TODAS LAS PRUEBAS PASARON: 16/16


![Resultado del testbench](https://raw.githubusercontent.com/Andy2335/Py02DispSec/main/doc/Imagenes/Captura%20de%20pantalla%202026-04-28%20204751.png)

---

### 9.4. Captura general de las ondas

Se debe colocará una captura general de las formas de onda generadas durante la simulación.


![Captura de ondas generales](https://raw.githubusercontent.com/Andy2335/Py02DispSec/main/doc/Imagenes/Captura%20de%20pantalla%202026-04-28%20205900.png)

---

### 9.5. Análisis de la simulación

Durante la simulación, el testbench presiona cada una de las teclas del teclado hexadecimal. Para cada tecla, el sistema debe activar la columna correspondiente, leer la fila simulada y entregar el código hexadecimal correcto.

Cuando el módulo detecta una tecla válida, la señal key_valid se activa durante un ciclo. En ese mismo momento, la salida key_code contiene el valor correspondiente a la tecla presionada.

Por ejemplo, si se simula la tecla 5, el sistema debe entregar:

    key_code = 4'h5
    key_valid = 1

El hecho de que las 16 pruebas pasen correctamente demuestra que el subsistema reconoce todas las combinaciones fila-columna del teclado hexadecimal.








