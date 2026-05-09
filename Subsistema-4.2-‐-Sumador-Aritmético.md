### 1. Descripción General

El subsistema toma dos cadenas binarias de 11 bits que representan los dos número ingresados para ser sumados. Los cuales fueron almacenados previamente en la FPGA por los subsistemas de teclado y control de entrada. En dónde estos serán sumado utilizando un sumador sincrónico y este resultado se enviá al submódulo de display de 7 segmentos para ser mostrado al usuario.


### 2. Arquitectura
Este módulo utiliza de manera secuencial registros para calcular y almacenar la suma de ambos datos recibidos. Este funciona con un relog de 27MHz
y despliga su resultado en el flanco positivo del reloj.


#### 2.1 Diagrama de bloques 


flowchart LR
    A[dato_a<br/>11 bits] --> S[Sumador combinacional<br/>dato_a + dato_b]
    B[dato_b<br/>11 bits] --> S

    S --> SE[suma_extendida<br/>12 bits]

    SE --> R0[Bits 10:0<br/>Resultado parcial]
    SE --> R1[Bit 11<br/>Carry-out / Overflow]

    CLK[clk] --> REG[Registro de salida<br/>always_ff]
    RST[rst] --> REG

    R0 --> REG
    R1 --> REG

    REG --> OUT1[resultado<br/>11 bits]
    REG --> OUT2[overflow<br/>1 bit]