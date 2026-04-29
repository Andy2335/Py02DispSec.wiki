## 1. Módulo de control de entrada

El módulo de control se encarga de administrar la captura de los dos números ingresados desde el teclado hexadecimal. Su función principal es decidir cuándo se está ingresando el primer número, cuándo se está ingresando el segundo número y cuándo debe mostrarse el resultado de la suma.

Este subsistema está formado principalmente por dos módulos:

| Módulo | Función |
|---|---|
| `constructor_numero` | Construye un número decimal a partir de los dígitos ingresados por teclado. Cada nuevo dígito se agrega desplazando el número anterior una posición decimal. |
| `control_entrada_fsm` | Implementa la máquina de estados que controla la entrada del número A, la entrada del número B, el cálculo y la visualización del resultado. |

---

## 2. Submódulos utilizados:

### 2.1. constructor_numero.sv

Este módulo recibe dígitos individuales de 4 bits y construye un número decimal de hasta tres dígitos.

Cada vez que la señal `cargar_digito` está activa y el dígito recibido es válido, el número se actualiza mediante la operación:

    numero <= (numero * 10) + digito

De esta forma, si se ingresan los dígitos `1`, `2` y `3`, el módulo construye progresivamente:

    0 → 1 → 12 → 123

#### Señales principales

| Señal | Dirección | Función |
|---|---|---|
| `clk` | Entrada | Reloj principal del sistema. |
| `rst` | Entrada | Reinicia el número y la cantidad de dígitos. |
| `limpiar` | Entrada | Borra el número almacenado. |
| `cargar_digito` | Entrada | Habilita la carga de un nuevo dígito. |
| `digito` | Entrada | Dígito hexadecimal recibido desde el teclado. |
| `numero` | Salida | Número decimal construido. |
| `cantidad_digitos` | Salida | Cantidad de dígitos ingresados. |
| `lleno` | Salida | Indica que ya se alcanzó el máximo de dígitos permitidos. |

#### Condiciones de carga

El módulo solo carga un nuevo dígito si se cumplen estas condiciones:

| Condición | Descripción |
|---|---|
| `cargar_digito = 1` | El control habilita la carga. |
| `lleno = 0` | Aún no se han ingresado los tres dígitos máximos. |
| `digito <= 9` | La tecla presionada corresponde a un número decimal. |

> El módulo ignora teclas no numéricas como `A`, `B`, `C`, `D`, `*` o `#`, ya que estas se usan como teclas de control.

---

### 2.2. control_entrada_fsm.sv

Este módulo implementa la máquina de estados principal del sistema de entrada. Recibe las teclas detectadas por el subsistema de teclado y genera las señales de control necesarias para cargar los números, limpiar el sistema o calcular el resultado.

La FSM tiene tres estados principales:

| Estado | Función |
|---|---|
| `INGRESO_A` | Permite ingresar los dígitos del primer número. |
| `INGRESO_B` | Permite ingresar los dígitos del segundo número. |
| `MOSTRAR_RESULTADO` | Muestra el resultado de la suma. |

---

## 3. Función de las teclas especiales

| Tecla | Código | Función |
|---|---|---|
| `A` | `4'hA` | Confirma el primer número y pasa al ingreso del segundo número. |
| `B` | `4'hB` | Calcula la suma y pasa al estado de resultado. |
| `C` | `4'hC` | También permite calcular la suma y mostrar el resultado. |
| `D` | `4'hD` | Limpia el sistema y regresa al ingreso del primer número. |
| `0` a `9` | `4'h0` a `4'h9` | Se cargan como dígitos del número actual. |

---

## 4. Señales de control generadas

| Señal | Función |
|---|---|
| `limpiar` | Borra los números ingresados y reinicia el flujo de captura. |
| `cargar_a` | Habilita la carga de un dígito en el primer número. |
| `cargar_b` | Habilita la carga de un dígito en el segundo número. |
| `calcular` | Indica que debe realizarse la suma. |
| `seleccion_display` | Selecciona qué valor debe mostrarse en los displays. |

Codificación de `seleccion_display`:

| Valor | Dato mostrado |
|---|---|
| `2'd0` | Número A |
| `2'd1` | Número B |
| `2'd2` | Resultado |

---

## 5. Diagrama de estados de la FSM

```mermaid
stateDiagram-v2
    direction LR

    [*] --> INGRESO_A

    INGRESO_A --> INGRESO_A : tecla 0-9 / cargar_a
    INGRESO_A --> INGRESO_B : tecla A
    INGRESO_A --> INGRESO_A : tecla D / limpiar

    INGRESO_B --> INGRESO_B : tecla 0-9 / cargar_b
    INGRESO_B --> MOSTRAR_RESULTADO : tecla B o C / calcular
    INGRESO_B --> INGRESO_A : tecla D / limpiar

    MOSTRAR_RESULTADO --> MOSTRAR_RESULTADO : mostrar resultado
    MOSTRAR_RESULTADO --> INGRESO_A : tecla D / limpiar
```
---

## 6. Diagrama de bloques de control

```mermaid
flowchart LR

    KEY[key_valid + key_code]
    A_LLENO[a_lleno]
    B_LLENO[b_lleno]
    FSM[control_entrada_fsm]

    CARGA_A[cargar_a]
    CARGA_B[cargar_b]
    LIMPIAR[limpiar]
    CALCULAR[calcular]
    DISPLAY[seleccion_display]

    CONSA[constructor_numero A]
    CONSB[constructor_numero B]

    KEY --> FSM
    A_LLENO --> FSM
    B_LLENO --> FSM

    FSM --> CARGA_A
    FSM --> CARGA_B
    FSM --> LIMPIAR
    FSM --> CALCULAR
    FSM --> DISPLAY

    CARGA_A --> CONSA
    CARGA_B --> CONSB
    LIMPIAR --> CONSA
    LIMPIAR --> CONSB

    classDef entrada fill:#D6EAF8,stroke:#1B4F72,stroke-width:2px,color:#000;
    classDef proceso fill:#D5F5E3,stroke:#145A32,stroke-width:2px,color:#000;
    classDef salida fill:#FADBD8,stroke:#922B21,stroke-width:2px,color:#000;

    class KEY,A_LLENO,B_LLENO entrada;
    class FSM,CONSA,CONSB proceso;
    class CARGA_A,CARGA_B,LIMPIAR,CALCULAR,DISPLAY salida;
```
---

## 7. Funcionamiento general del control

El sistema inicia en el estado `INGRESO_A`. En este estado, los dígitos numéricos presionados se cargan en el primer número mediante la señal `cargar_a`.

Cuando el usuario presiona la tecla `A`, la FSM cambia al estado `INGRESO_B`. A partir de ese momento, los dígitos numéricos se cargan en el segundo número mediante la señal `cargar_b`.

Cuando el usuario presiona la tecla `B` o la tecla `C`, la FSM activa la señal `calcular` y pasa al estado `MOSTRAR_RESULTADO`. En este estado, el sistema selecciona el resultado para mostrarlo en los displays.

En cualquier momento, si el usuario presiona la tecla `D`, se activa la señal `limpiar` y el sistema vuelve al estado inicial `INGRESO_A`.

---

## 8. Ejemplo de operación

La persona quiere ingresal los números:

    123 + 45

La secuencia de teclas sería:

    1 → 2 → 3 → A → 4 → 5 → B

El funcionamiento sería:

| Tecla | Estado actual | Acción realizada |
|---|---|---|
| `1` | `INGRESO_A` | Carga el dígito 1 en A |
| `2` | `INGRESO_A` | Actualiza A: 12 |
| `3` | `INGRESO_A` | Actualiza A: 123 |
| `A` | `INGRESO_A` | Cambia al ingreso del número B |
| `4` | `INGRESO_B` | Carga el dígito 4 en B |
| `5` | `INGRESO_B` | Actualiza B: 45 |
| `B` | `INGRESO_B` | Activa `calcular` y muestra el resultado |

Resultado esperado:

    A = 123
    B = 45
    Resultado = 168

---

## 9. Verificación mediante testbench

La verificación del módulo de control se realiza con el archivo `tb_control_entrada.sv`. Este testbench permite comprobar que la FSM responde correctamente a las teclas de entrada y genera las señales de control esperadas.


![Resultado testbench control](https://raw.githubusercontent.com/Andy2335/Py02DispSec/main/doc/Imagenes/Cptura%20control%20tb.png)

---

## 10. Captura general de ondas

![Ondas generales control](https://raw.githubusercontent.com/Andy2335/Py02DispSec/main/doc/Imagenes/Camptura%20wv%20tb.png)

