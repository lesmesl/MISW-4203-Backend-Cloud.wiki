# Entrega 1 - Análisis de Capacidad: Aplicaciones Web Escalables en un Entorno Tradicional

## Objetivos

- Diseñar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. Los resultados se expresarán en el documento del plan de análisis de capacidad, simulando el acceso, la carga, el estrés y la utilización de la aplicación.
- Dimensionar la capacidad de una aplicación y su infraestructura de soporte.

## Análisis de Capacidad

El plan de análisis de capacidad para la aplicación web desarrollada para la International FPV Drone Racing League (IDRL) tiene como objetivo garantizar que la aplicación pueda soportar la carga esperada sin degradar su rendimiento.

Para las pruebas de Carga por restricción del sistema se determina que la capacidad máxima del video a procesar será de 100MB y se estima que el tamaño promedio de los videos será de 50MB.

Las pruebas de estrés evalúaran la capacidad de procesamiento, los tiempos de respuesta y la utilización de recursos. Estas métricas son indispensables para diseñar experimentos efectivos y exhaustivos:

- **Capacidad de Procesamiento (Throughput):** Cantidad de trabajo efectuado en un periodo definido de tiempo, como transacciones por minuto. Con un video de un tamaño de 50MB, determinar el número máximo de transacciones por unidad de tiempo del sistema. Con un video del tamaño máximo, determinar el número máximo de transacciones por unidad de tiempo del sistema.
- **Tiempo de Respuesta (Response Time):** Tiempo que transcurre desde que el usuario envía una transacción hasta que recibe la respuesta completa. El primer set de pruebas con un video de 50MB y el segundo set de pruebas con un video de 100MB.
- **Utilización (Utilization):** Porcentaje que representa qué tan ocupado se encuentra un recurso (CPU, Mem, I/O, etc) en un momento específico.

### Diseño de la Carga Efectiva

#### Escenarios de prueba

1. **Pruebas con un video de tamaño promedio:** Evaluar la capacidad de procesamiento, el tiempo de respuesta y la utilización con videos de 50MB.
2. **Pruebas con un video de tamaño máximo:** Evaluar el rendimiento del sistema con videos de 100MB para probar los límites de capacidad del sistema y determinar si puede manejar cargas más pesadas sin degradación significativa del rendimiento.
3. **Prueba especial con un video de un tamaño 1GB:** Realizar una prueba de estrés adicional con un video de tamaño considerablemente mayor para evaluar la robustez del sistema ante cargas extremas.

#### Esquema de concurrencia

El principal objetivo de las pruebas de ramp-up es identificar cómo se comporta la aplicación durante varios niveles de carga y encontrar los puntos en los cuales su rendimiento comienza a degradarse. Las áreas claves que se evalúan incluyen:

- **Capacidad de Carga:** Determinar hasta qué punto puede aumentar la carga antes de que el sistema falle o su rendimiento se deteriore significativamente.
- **Puntos de Fallo:** Identificar errores producto de la carga que indisponibilizan el sistema.
- **Comportamiento bajo Estrés:** Observar cómo se comporta el sistema bajo una carga continua, especialmente en términos de uso de recursos como CPU, memoria y red.

#### Ratificación de resultados

Todos los escenarios se validarán 3 veces con el fin de evitar sesgos estacionales.

#### Infraestructura Requerida para las Pruebas

Utilizaremos una instancia de cómputo en Amazon EC2, configurada con capacidades adecuadas de CPU, memoria y disco, para ejecutar nuestras pruebas de carga. Esta infraestructura actuará como cliente simulado, generando la carga necesaria para evaluar el rendimiento de nuestra aplicación.

### [Documento E1 - Plan de Análisis de Capacidad]()