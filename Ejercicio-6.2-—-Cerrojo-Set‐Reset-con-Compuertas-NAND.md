# Ejercicio 6.2 — Cerrojo Set-Reset con Compuertas NAND

---

## Introducción

Se construyó un cerrojo SR sincronizado con reloj usando compuertas NAND (74HC00), con la señal de CLK generada desde la FPGA TangNano 9K a aproximadamente 1.8432 MHz.

---

## Tabla de verdad

| CLK | S | R | Q | Q̄ | Observación |
|:---:|:---:|:---:|:---:|:---:|---|
| ↑ | 0 | 1 | 1 | 0 | Set |
| ↑ | 1 | 0 | 0 | 1 | Reset |
| ↑ | 1 | 1 | Q | Q̄ | Memoria |
| ↑ | 0 | 0 | - | - | Estado prohibido |
| 0 | × | × | Q | Q̄ | Bloqueado |

---

## Generación del reloj desde la FPGA

```systemverilog
module top #(
    parameter integer SYS_CLK_HZ    = 27_000_000,
    parameter integer TARGET_CLK_HZ =  1_843_200
)(
    input  logic sys_clk,
    output logic clk_out
);
    localparam integer CLK_DIVIDER = SYS_CLK_HZ / (2 * TARGET_CLK_HZ);

    logic        clk_1m8 = 1'b0;
    logic [31:0] clk_cnt = 32'd0;

    always_ff @(posedge sys_clk) begin
        if (clk_cnt >= CLK_DIVIDER - 1) begin
            clk_cnt <= 32'd0;
            clk_1m8 <= ~clk_1m8;
        end else begin
            clk_cnt <= clk_cnt + 32'd1;
        end
    end

    GSR GSR(.GSRI(1'b1));
    assign clk_out = clk_1m8;

endmodule
```

Frecuencia real generada: `27 MHz / (2 × 7) ≈ 1.928 MHz`

---

## Fotos del montaje

### Protoboard

![Circuito montado](https://github.com/Andy2335/Py02DispSec/blob/main/doc/Imagenes/20260507_134925%5B1%5D.jpg)


---

### Osciloscopio — Señal CLK (~1.6667 MHz medida)

El osciloscopio DSO-X2002A midió una frecuencia de **1.6667 MHz** (1/ΔX con ΔX = 600 ns), cercana al objetivo de 1.8432 MHz. La señal se observa como onda cuadrada estable en modo digital D0.

![Osciloscopio](https://github.com/Andy2335/Py02DispSec/blob/main/doc/Imagenes/IMG-20260508-WA0029.jpg)

---

## Análisis

El cerrojo SR con NAND opera con **lógica activa en bajo**. Las dos compuertas están en retroalimentación cruzada, de modo que la salida de cada una alimenta una entrada de la otra.

- **S=0:** Q se fuerza a 1, Q̄ a 0.
- **R=0:** Q̄ se fuerza a 1, Q a 0.
- **S=1, R=1:** El latch retiene su estado anterior (memoria).
- **S=0, R=0:** Estado prohibido — ambas salidas en 1, resultado indeterminado al salir.

El reloj sincroniza los cambios: con CLK=0 el cerrojo queda bloqueado sin importar S y R.

---

## Conclusiones

- El cerrojo SR sincronizado solo cambia durante el semiciclo alto del reloj.
- El estado prohibido (S=0, R=0) produce salidas inválidas y debe evitarse.
- La frecuencia medida en el osciloscopio fue 1.6667 MHz, coherente con el divisor implementado.


