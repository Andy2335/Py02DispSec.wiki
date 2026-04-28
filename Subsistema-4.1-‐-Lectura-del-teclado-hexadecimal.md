## Descripción General
El subsistema de lectura del teclado tiene como función capturar de forma confiable el valor de cada tecla presionada en un teclado mecánico hexadecimal de formato 4×4, entregando al resto del sistema una señal de dato válido (`key_valid`) y el código de la tecla (`key_code`) estrictamente sincronizados al reloj interno de 27 MHz.

El teclado hexadecimal está organizado en un arreglo matricial de 4 filas por 4 columnas. Cuando el usuario presiona una tecla, se cierra el contacto eléctrico en la intersección de una fila y una columna específicas. Para identificar qué tecla fue presionada, el subsistema implementa la técnica de barrido de columnas con contador de anillo: se activa una columna a la vez de forma cíclica (llevando esa columna a nivel bajo) y se muestrea el estado de las cuatro filas. Si alguna fila muestra nivel bajo durante el barrido de una columna dada, se deduce el par fila-columna que identifica unívocamente la tecla.


## Arquitectura y diagrama de bloques
El subsistema `teclado_hex` está compuesto por cinco módulos jerarquizados:

```mermaid
flowchart TD
    A([rows_async\n4 bits]) --> B[sincronizador\nDoble registro FF]
    B --> C[antirrebote\nFiltro de estabilidad]
    C --> D[decodificador_teclado\nLUT fila × columna]

    E([clk 27 MHz]) --> F[generador_tick\nDivisor de frecuencia]
    F -->|scan_tick| G[escaner_teclado\nContador de anillo]

    G -->|col_idx| H[(col_idx_d\nRegistro de retardo)]
    H --> D

    G -->|cols 4 bits| I([Pines columnas\nteclado físico])

    D -->|key_found_raw\nkey_code_raw| J[teclado_hex\nDetección de flanco]
    J --> K([key_valid])
    J --> L([key_code\n4 bits])

    style A fill:#e8f4f8,stroke:#2980b9,color:#1a5276
    style I fill:#e8f4f8,stroke:#2980b9,color:#1a5276
    style K fill:#eafaf1,stroke:#27ae60,color:#1e8449
    style L fill:#eafaf1,stroke:#27ae60,color:#1e8449
    style E fill:#fef9e7,stroke:#f39c12,color:#7d6608
    style H fill:#f4f6f7,stroke:#7f8c8d,color:#2c3e50
```

| Módulo | Función |
| :--- | :--- |
| **`generador_tick`** | Divide el reloj de 27 MHz para generar un pulso de habilitación a la frecuencia de barrido. |
| **`escaner_teclado`** | Implementa el contador de anillo que activa cada columna secuencialmente. |
| **`sincronizador`** | Elimina la metaestabilidad de las señales de fila asincrónicas mediante doble registro. |
| **`antirrebote`** | Filtra el ruido mecánico de cada fila mediante un contador de estabilidad independiente por bit. |
| **`decodificador_teclado`** | Decodifica el par (columna activa, fila activa) al código hexadecimal de la tecla. |

***
### Módulo `generador_tick`
Este módulo genera una señal de habilitación (`tick`) de un ciclo de duración cada vez que un contador interno alcanza el valor `DIV - 1`. Esta señal controla la frecuencia de barrido del escáner de columnas.
Parámetro configurable:
| Parámetro | Valor por defecto | Descripción |
| :--- | :--- | :--- |
| **`DIV`** | 27000 | Divisor de frecuencia. Con CLK = 27 MHz → tick cada 1 ms |

#### Frecuencia de barrido resultante:

$$f_{tick} = \frac{f_{CLK}}{DIV} = \frac{27\,000\,000}{27\,000} = 1\,000 \text{ Hz}$$

#### Con cuatro columnas, cada columna se activa durante:

$$T_{col} = \frac{1}{f_{tick}} = 1 \text{ ms}$$

#### Comportamiento del registro de salida:

imagen make wave 

***
### Módulo `escaner_teclado`
Implementa el contador de anillo que determina qué columna del teclado se encuentra activa en cada momento. El contador `col_idx` (2 bits) se incrementa en cada pulso `scan_tick`, ciclando entre 0 y 3.

#### Codificación de columnas activas (lógica negada — activo en bajo):
| `col_idx` | `cols[3:0]` | Columna activa |
| :--- | :--- | :--- |
| **0** | `4'b1110` | Columna 0 |
| **1** | `4'b1101` | Columna 1 |
| **2** | `4'b1011` | Columna 2 |
| **3** | `4'b0111` | Columna 3 |

La señal `cols `se lleva directamente a los pines físicos de columna del teclado. El patrón de un solo cero rotando corresponde a un contador de anillo implementado mediante decodificador, lo que garantiza que en todo momento exactamente una columna sea activada.

***
### Módulo `sincronizador`
Las señales de fila (`rows_async`) provienen del exterior de la FPGA y son por naturaleza asincrónicas respecto al reloj interno. Muestrear directamente una señal asincrónica puede provocar metaestabilidad en los flip-flops de entrada, llevando al sistema a estados indeterminados.

El sincronizador implementa la solución estándar: dos registros en cascada (doble flip-flop), que permiten que cualquier evento metaestable se resuelva antes de que la señal sea consumida por la lógica downstream. Con un reloj de 27 MHz, el tiempo de resolución disponible entre etapas es:

$$T_{resolución} = \frac{1}{f_{CLK}} = 37.04 \text{ ns}$$

Este tiempo es suficiente para que la probabilidad de fallo por metaestabilidad sea despreciable en aplicaciones de baja frecuencia como la lectura de teclado.

**Cadena de sincronización:**
```mermaid
graph LR
    %% Definición de Nodos
    A([rows_async]) 
    B[FF Stage 1]
    C[FF Stage 2]
    D([sync_out])

    %% Conexiones con etiquetas en blanco puro
    A -- "Ciclo n" --> B
    B -- "Ciclo n+1" --> C
    C -- "Ciclo n+2" --> D

    %% Estilos basados en tu esquema original
    %% Entradas (Azul claro/oscuro)
    style A fill:#e8f4f8,stroke:#2980b9,color:#1a5276
    
    %% Etapas de Flip-Flop (Gris de registro/retardo)
    style B fill:#f4f6f7,stroke:#7f8c8d,color:#2c3e50
    style C fill:#f4f6f7,stroke:#7f8c8d,color:#2c3e50
    
    %% Salida (Verde éxito)
    style D fill:#eafaf1,stroke:#27ae60,color:#1e8449

    %% Configuración de flechas y texto (Blanco para contraste en fondo negro)
    linkStyle 0,1,2 stroke:#ffffff,stroke-width:2px,color:#ffffff
```
El módulo es paramétrico en `WIDTH`, por lo que sincroniza los 4 bits de filas en un solo instancia.

***
### Módulo `antirrebote`
Cuando una tecla mecánica es presionada o liberada, los contactos rebotan eléctricamente durante un tiempo típico de entre 5 ms y 20 ms, generando transiciones espurias que el sincronizador no puede filtrar (pues estas señales son perfectamente estables — simplemente son incorrectas).

El módulo `antirrebote` implementa un filtro de estabilidad por contador independiente por bit: una señal de entrada solo se propaga a la salida cuando ha permanecido estable (sin cambiar) durante `COUNT_MAX` ciclos consecutivos de reloj. Si se detecta cualquier cambio, el contador se reinicia.
