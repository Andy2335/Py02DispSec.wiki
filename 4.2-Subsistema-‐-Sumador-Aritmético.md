### 1. Descripción General

El subsistema toma dos cadenas binarias de 11 bits que representan los dos número ingresados para ser sumados. Los cuales fueron almacenados previamente en la FPGA por los subsistemas de teclado y control de entrada. En dónde estos serán sumado utilizando un sumador sincrónico y este resultado se enviá al submódulo de display de 7 segmentos para ser mostrado al usuario.


### 2. Arquitectura
Este módulo utiliza de manera secuencial registros para calcular y almacenar la suma de ambos datos recibidos. Este funciona con un relog de 27MHz
y despliga su resultado en el flanco positivo del reloj.

![Bloque Sub módulo sumador](https://github.com/Andy2335/Py02DispSec/blob/f4a58640d4f67a307a2bedc0c6f2803079c28422/doc/Imagenes/M%C3%B3dulos%20Proyecto%20(1).png)


### 3. Diagrama de bloques 

```mermaid
flowchart TB
    subgraph Entradas
        A["dato_a [10:0]"]
        B["dato_b [10:0]"]
        CLK["clk"]
        RST["rst"]
    end

    subgraph Logica_Combinacional
        SUM["Sumador binario de 11 bits"]
        EXT["suma_extendida [11:0]"]
    end

    subgraph Logica_Secuencial
        REG["Registro de salida<br/>always_ff<br/>posedge clk / posedge rst"]
    end

    subgraph Salidas
        RES["resultado [10:0]"]
        OV["overflow"]
    end

    A --> SUM
    B --> SUM
    SUM --> EXT

    EXT -->|"bits [10:0]"| REG
    EXT -->|"bit [11]"| REG

    CLK --> REG
    RST --> REG

    REG --> RES
    REG --> OV

```

---

### 4. Programación VHVL del decodificador:
[Lógica Secuencial Submódulo Sumador Aritmético](https://github.com/Andy2335/Py02DispSec/blob/4b499fd0cde174e7593b355c9910981ad69f77e5/src/Modulos/Calculo_Suma/suma_aritmetica_11bits.sv)

### 5. Generación y pruebas Testbench:
[Testbench Submódulo Sumador Aritmético](https://github.com/Andy2335/Py02DispSec/blob/4b499fd0cde174e7593b355c9910981ad69f77e5/src/Py02_Principal/sim/suma_aritmetica_8bits_tb.sv)
