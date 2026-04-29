### 1. Descripción General

El subsistema de despliegue toma los datos en formato BCD (Binary Coded Decimal) provenientes de los subsistemas de captura y suma, y los presenta de forma decimal en cuatro dispositivos de 7 segmentos conectados en una protoboard. Dado que los cuatro dígitos comparten los mismos pines de segmento, el subsistema implementa un esquema de multiplexeo por tiempo: cada dígito se activa de forma individual y cíclica a una frecuencia suficientemente alta para que, por persistencia visual, el observador perciba los cuatro dígitos encendidos simultáneamente.

El módulo opera exclusivamente con el reloj interno de 27 MHz de la Tang Nano 9K. No se utiliza ningún reloj derivado como señal de reloj; la cadencia de refresco se genera mediante un divisor de frecuencia interno basado en un contador, cuya salida actúa como habilitación síncrona.

