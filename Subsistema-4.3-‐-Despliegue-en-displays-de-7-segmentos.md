### 1. Descripción General

El subsistema de despliegue toma los datos en formato BCD (Binary Coded Decimal) provenientes de los subsistemas de captura y suma, y los presenta de forma decimal en cuatro dispositivos de 7 segmentos conectados en una protoboard. Dado que los cuatro dígitos comparten los mismos pines de segmento, el subsistema implementa un esquema de multiplexeo por tiempo: cada dígito se activa de forma individual y cíclica a una frecuencia suficientemente alta para que, por persistencia visual, el observador perciba los cuatro dígitos encendidos simultáneamente.

El módulo opera exclusivamente con el reloj interno de 27 MHz de la Tang Nano 9K. No se utiliza ningún reloj derivado como señal de reloj; la cadencia de refresco se genera mediante un divisor de frecuencia interno basado en un contador, cuya salida actúa como habilitación síncrona.

### 2. Arquitectura
El módulo `display_4dig_mux` integra en un único bloque tres funciones:
1. Generación de la base de tiempo de refresco mediante un contador divisor.
2. Selección del dígito activo mediante un contador de 2 bits que cicla entre los cuatro dígitos.
3. Decodificación BCD a 7 segmentos mediante una tabla LUT combinacional.

Todas las salidas están registradas sincrónicamente, garantizando que los pines de segmento y de dígito cambien en el mismo flanco de reloj y nunca de forma asincrónica.

#### 2.1 Diagrama de bloques 

```mermaid
flowchart TD
    CLK([clk 27 MHz]) --> DIV[Contador divisor\nTICKS_PER_DIGIT]
    RST([rst]) --> DIV

    DIV -->|refresh_cnt == TICKS_PER_DIGIT-1| SEL[Contador de selección\nsel 2 bits]

    D0([d0 unidades]) --> MUX[Mux 4:1\ndigit_val y dig_raw]
    D1([d1 decenas])  --> MUX
    D2([d2 centenas]) --> MUX
    D3([d3 millares]) --> MUX
    SEL -->|sel| MUX

    MUX -->|digit_val| LUT[Decodificador BCD\n7 segmentos LUT]
    MUX -->|dig_raw| OREG[Registro de salida\nalways_ff]
    LUT -->|seg_raw| OREG

    OREG -->|COMMON_ANODE ? ~seg : seg| SEGOUT([seg 7 bits])
    OREG -->|COMMON_ANODE ? ~dig : dig| DIGOUT([dig 4 bits])

    style CLK fill:#fef9e7,stroke:#f39c12,color:#7d6608
    style RST fill:#fef9e7,stroke:#f39c12,color:#7d6608
    style D0 fill:#e8f4f8,stroke:#2980b9,color:#1a5276
    style D1 fill:#e8f4f8,stroke:#2980b9,color:#1a5276
    style D2 fill:#e8f4f8,stroke:#2980b9,color:#1a5276
    style D3 fill:#e8f4f8,stroke:#2980b9,color:#1a5276
    style SEGOUT fill:#eafaf1,stroke:#27ae60,color:#1e8449
    style DIGOUT fill:#eafaf1,stroke:#27ae60,color:#1e8449
```

#### 2.2 Parámetros Configurables
| Parámetro       | Tipo     | Valor por defecto | Descripción                                    |
|:---------------:|:--------:|------------------ |------------------------------------------------|
| **`CLK_FREQ`**        | `integer`  | `27_000_000 `       | Frecuencia del reloj del sistema en Hz         |
| **`REFRESH_HZ`**      | `integer`  | `1000`              | Frecuencia de refresco total del display en Hz |
| **`COMMON_ANODE `**   | `logic `   | `1 `                | 1 = ánodo común, 0 = cátodo común              |

### 3. Base de tiempo de refresco

El refresco multiplexado requiere que cada dígito sea activado durante un tiempo fijo antes de ceder el turno al siguiente. El parámetro clave es `TICKS_PER_DIGIT`, calculado como:

$$TICKS\_PER\_DIGIT = \frac{f_{CLK}}{f_{REFRESH} \times 4}$$

Con los valores por defecto:

$$TICKS\_PER\_DIGIT = \frac{27\,000\,000}{1000 \times 4} = 6\,750\ \text{ciclos}$$

Esto implica que cada dígito permanece activo durante:

$$T_{digito} = \frac{TICKS\_PER\_DIGIT}{f_{CLK}} = \frac{6\,750}{27\,000\,000} = 250\ \mu\text{s}$$

Y la frecuencia de refresco percibida por el ojo humano (frecuencia a la que cada dígito se enciende) es:

$$f_{refresco} = \frac{f_{CLK}}{TICKS\_PER\_DIGIT \times 4} = \frac{27\,000\,000}{6\,750 \times 4} = 1\,000\ \text{Hz}$$

Esta frecuencia es ampliamente superior al umbral de fusión visual humano (aproximadamente 50–60 Hz), por lo que los cuatro dígitos se perciben encendidos de forma continua y sin parpadeo visible.

> **Nota de diseño:** el valor `REFRESH_HZ` debe elegirse de modo que `CLK_FREQ / (REFRESH_HZ × 4)` sea un entero exacto. Con `CLK_FREQ = 27_000_000` y `REFRESH_HZ = 1000` el resultado es exacto (6750). Si se modifican estos parámetros, debe verificarse que no exista residuo en la división o el refresco presentará irregularidades periódicas.

### 4. Selección del dígito activo
Un contador de 2 bits (`sel`) se incrementa cada vez que `refresh_cnt` alcanza `TICKS_PER_DIGIT - 1`. Este contador determina simultáneamente:

* Cuál de los cuatro valores de entrada (`d0–d3`) se envía al decodificador.
* Qué bit de `dig_raw` se activa para habilitar el dígito físico correspondiente.

Codificación de activación de dígitos (lógica activa en alto, cátodo común):
| sel   | Dígito activo | dig_raw   | Entrada seleccionada |
|:-----:|:-------------:|:----------|:---------------------|
| `2'd0` | Unidades      | `4'b0001 `  | `d0 `                  |
| `2'd1 `| Decenas       | `4'b0010 `  | `d1`                   |
| `2'd2` | Centenas      | `4'b0100`   | `d2`                   |
| `2'd3` | Millares      | `4'b1000 `  | `d3`                   |

Ambas señales (`digit_val` y `dig_raw`) se generan en un único bloque `always_comb`, garantizando coherencia entre el dígito habilitado y el valor que se decodifica.

### 5. Decodificador BCD a 7 segmentos
La conversión de valor BCD (0–9) al patrón de 7 segmentos se implementa como una tabla LUT combinacional. El orden de bits es:

```
seg[6:0] = { g, f, e, d, c, b, a }
```
Donde cada letra corresponde al segmento estándar del display: <br />

<img width="700" src="https://github.com/user-attachments/assets/0150f4dd-5e89-4f28-a709-c2e97863eebf" /> <br />

#### Tabla de decodificación:

| Dígito  | seg[6:0] (gfedcba) | Segmentos activos   |
|---------|--------------------|---------------------|
| 0       | `0111111 `           | a b c d e f         |
| 1       | `0000110  `          | b c                 |
| 2       | `1011011 `           | a b d e g           |
| 3       | `1001111 `           | a b c d g           |
| 4       | `1100110`            | b c f g             |
| 5       | `1101101`            | a c d f g           |
| 6       | `1111101  `          | a c d e f g         |
| 7       | `0000111 `           | a b c               |
| 8       | `1111111  `          | a b c d e f g       |
| 9       |` 1101111 `           | a b c d f g         |
| default | `0000000 `           | (apagado)           |

El caso `default` apaga todos los segmentos ante cualquier entrada fuera del rango BCD válido, evitando la visualización de patrones incoherentes.

### 5.1 Salidas registradas y manejo de polaridad
Las señales `seg` y `dig` se registran sincrónicamente en un bloque `always_ff`. Esto tiene dos propósitos:

1. **Eliminar glitches de transición:** en un diseño puramente combinacional, `dig `y `seg` podrían cambiar en instantes ligeramente distintos durante una transición de `sel`, activando momentáneamente el dígito incorrecto con el segmento correcto o viceversa. Al registrar ambas salidas, el cambio ocurre en el mismo flanco de reloj.
2. **Cumplir con el diseño sincrónico:** todas las salidas del subsistema deben estar registradas según las pautas del curso, manteniendo el flujo de datos completamente síncrono.

La inversión de polaridad se aplica directamente en el registro de salida:
```
seg <= COMMON_ANODE ? ~seg_raw : seg_raw;
dig <= COMMON_ANODE ? ~dig_raw : dig_raw;
```

