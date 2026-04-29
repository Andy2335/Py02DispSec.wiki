# Subsistema de Lectura de Teclado Hexadecimal

---

## 1. Resumen

Este repositorio contiene el diseño, implementación y verificación del subsistema de lectura de un teclado hexadecimal matricial 4x4. El objetivo principal del módulo es detectar correctamente una tecla presionada, sincronizar las señales externas con el reloj interno de la FPGA, eliminar rebotes mecánicos y entregar un código hexadecimal de 4 bits junto con una señal de validación.

Este subsistema forma parte de un sistema digital mayor encargado de capturar dos números decimales positivos de hasta tres dígitos, sumarlos sin signo y desplegar el resultado en cuatro displays de 7 segmentos.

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

El subsistema trabaja mediante un **barrido de columnas**. En cada instante se activa una columna del teclado y se observan las filas. Si una tecla está presionada, una de las filas cambia de estado. La combinación entre la **columna activa** y la **fila detectada** permite saber cuál tecla fue presionada.

El flujo general del subsistema es el siguiente:

1. El módulo `generador_tick` produce un pulso lento a partir del reloj principal.
2. El módulo `escaner_teclado` cambia la columna activa en cada `scan_tick`.
3. Las filas externas del teclado entran por la señal `rows_async`.
4. El módulo `sincronizador` registra las señales externas para reducir problemas de metaestabilidad.
5. El módulo `antirrebote` espera que las señales se mantengan estables antes de aceptarlas.
6. El módulo `decodificador_teclado` convierte la combinación fila-columna en un código hexadecimal.
7. El módulo `teclado_hex` genera la señal `key_valid` y entrega el valor final por `key_code`.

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

## 7. Ruta de datos

La ruta de datos principal del subsistema es:

rows_async
   ↓
sincronizador
   ↓
rows_sync
   ↓
antirrebote
   ↓
rows_clean
   ↓
decodificador_teclado
   ↓
key_code_raw / key_found_raw
   ↓
teclado_hex
   ↓
key_code / key_valid

Las columnas siguen esta ruta de control:

scan_tick
   ↓
escaner_teclado
   ↓
col_idx / cols
   ↓
teclado hexadecimal


---

## 8. Descripción de módulos

### 8.1. generador_tick.sv

Este módulo genera un pulso de un ciclo de reloj cada cierta cantidad de ciclos. Se utiliza para obtener una base de tiempo más lenta a partir del reloj principal de 27 MHz.

Parámetro principal:

    parameter int DIV = 27000

Con DIV = 27000, el pulso se genera aproximadamente cada:

    27000 / 27 MHz = 1 ms

Este pulso permite realizar el escaneo del teclado a una velocidad adecuada, evitando cambios demasiado rápidos que puedan afectar la detección de teclas.

---

### 8.2. escaner_teclado.sv

Este módulo realiza el barrido de las columnas del teclado hexadecimal. En cada pulso scan_tick, incrementa col_idx y activa una columna distinta.

La secuencia de activación es:

    col_idx = 0 → cols = 1110
    col_idx = 1 → cols = 1101
    col_idx = 2 → cols = 1011
    col_idx = 3 → cols = 0111

Cada columna se activa en bajo, mientras las demás permanecen en alto. Esto permite detectar en qué columna se encuentra la tecla presionada.

---

### 8.3. sincronizador.sv

Este módulo sincroniza las señales externas provenientes del teclado con el reloj interno de la FPGA.

Como las filas del teclado (rows_async) son señales asincrónicas, no pueden conectarse directamente a la lógica secuencial interna. Para evitar problemas de metaestabilidad, se utilizan dos etapas de registro:

    async_in → stage1 → stage2 → sync_out

Esto garantiza una señal más estable antes de pasar al siguiente bloque.

---

### 8.4. antirrebote.sv

Este módulo elimina los rebotes mecánicos producidos cuando una tecla se presiona o se libera.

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

---

### 9.4. Captura del resultado del testbench

En esta sección se debe colocar la captura de la terminal donde se observa que el testbench fue ejecutado correctamente y que las 16 pruebas pasaron.


![Resultado del testbench](doc/Imagenes/Captura%20de%20pantalla%202026-04-28%20204751.png)

---

### 9.5. Captura general de las ondas

En esta sección se debe colocar una captura general de las formas de onda generadas durante la simulación. Se recomienda mostrar las señales principales del sistema.

Señales sugeridas:

    clk
    rst
    scan_tick
    rows_async
    cols
    key_valid
    key_code


![Ondas generales del testbench](doc/Imagenes/Captura%20de%20pantalla%202026-04-28%20205900.png)

---

### 9.7. Análisis de la simulación

Durante la simulación, el testbench presiona cada una de las teclas del teclado hexadecimal. Para cada tecla, el sistema debe activar la columna correspondiente, leer la fila simulada y entregar el código hexadecimal correcto.

Cuando el módulo detecta una tecla válida, la señal key_valid se activa durante un ciclo. En ese mismo momento, la salida key_code contiene el valor correspondiente a la tecla presionada.

Por ejemplo, si se simula la tecla 5, el sistema debe entregar:

    key_code = 4'h5
    key_valid = 1

El hecho de que las 16 pruebas pasen correctamente demuestra que el subsistema reconoce todas las combinaciones fila-columna del teclado hexadecimal.








