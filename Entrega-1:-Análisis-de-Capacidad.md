# Entrega 1 - Análisis de Capacidad: Aplicaciones Web IDRL Escalables en un Entorno Tradicional

## Objetivos

- **Diseñar escenarios de prueba** que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. El resultado debe expresarse en este documento del plan de análisis de capacidad, simulando el acceso, la carga, el estrés y la utilización de la aplicación.
- **Seleccionar una herramienta para ejecutar las pruebas de estrés** que permitirán, apoyándose en el plan de pruebas, dimensionar la capacidad de una aplicación y su infraestructura de soporte.

## Análisis de Capacidad

El plan de análisis de capacidad busca garantizar que la aplicación web, desarrollada para la International FPV Drone Racing League (IDRL), soporte la carga esperada sin sufrir degradación en su rendimiento.

Para las pruebas de carga, el sistema establece que la capacidad máxima del video a procesar será de 100MB, mientras que el tamaño promedio de los videos oscilará entre 6 y 30MB.

### Herramienta para Análisis de Capacidad

**Herramienta Seleccionada:** Apache JMeter

Apache JMeter, desarrollada en Java como una aplicación de código abierto, efectúa pruebas de estrés en aplicaciones web HTTP. JMeter simula peticiones a nivel del protocolo HTTP, lo que facilita la representación de la carga de cientos de usuarios en una aplicación. Esta herramienta fue seleccionada por su capacidad para simular múltiples tipos de solicitudes y transacciones de manera simultánea, proporcionando análisis detallados de rendimiento y capacidad.

### Entorno de Prueba

El entorno de prueba incluye:
- **Infraestructura:** Servidores basados en Amazon EC2 dentro de AWS Academy, configurados específicamente para este proyecto.
- **Hardware:** Instancias con 8 vCPUs y 16GB de RAM.
- **Red:** Conectividad de alta velocidad para simular accesos concurrentes sin cuellos de botella de red.

### Criterios de Aceptación

Las pruebas de estrés evaluarán activamente la capacidad de procesamiento, los tiempos de respuesta y la utilización de recursos del sistema. Estas métricas resultan críticas para diseñar y ejecutar experimentos que sean efectivos y exhaustivos:

- **Capacidad de Procesamiento (Throughput):** Esta métrica mide la cantidad de trabajo que el sistema puede procesar en un periodo definido, como transacciones por minuto. El sistema determinará el número máximo de transacciones que puede manejar por unidad de tiempo con videos de 50MB y de 100MB. Se espera que el sistema sostenga un mínimo de 100 transacciones por segundo bajo estas condiciones.
- **Tiempo de Respuesta (Response Time):** Mide el intervalo desde que el usuario inicia una transacción hasta que el sistema entrega una respuesta completa. Las pruebas se realizarán en dos series: una con videos de tamaño entre 6MB y 30MB, y otra con videos de 100MB. El sistema deberá mantener el tiempo de respuesta por debajo de los 3 segundos, incluso con una carga de hasta 1000 usuarios simultáneos.
- **Utilización (Utilization):** Esta métrica indica el porcentaje de ocupación de recursos críticos del sistema como la CPU, memoria y operaciones de entrada/salida, en un momento dado. La CPU del sistema no excederá el 70% de su capacidad durante las pruebas de carga pico, asegurando capacidad suficiente para escalarse eficientemente sin comprometer el rendimiento.

### Diseño de la Carga Efectiva

#### Escenarios de prueba

1. **Pruebas con un video de tamaño promedio:**
   - **Objetivo:** Evaluar la capacidad de procesamiento, el tiempo de respuesta y la utilización con videos de 6MB y 50MB.
   - **Metodología:** Cargar videos de 6MB y 50MB en la plataforma para medir tiempos de carga y procesamiento.
   - **Métricas a Monitorear:** Throughput, tiempo de respuesta, y utilización de recursos.
2. **Pruebas con un video de tamaño máximo:**
   - **Objetivo:** Evaluar el rendimiento del sistema con videos de 100MB para determinar si puede manejar cargas pesadas sin degradación.
   - **Metodología:** Cargar un video de 100MB y monitorear el rendimiento del sistema.
   - **Métricas a Monitorear:** Tiempo de respuesta, throughput y utilización de la CPU y memoria.
3. **Prueba especial con un video de 1GB:**
   - **Objetivo:** Probar la robustez del sistema ante cargas extremas con un video de 1GB.
   - **Metodología:** Cargar y procesar un video de 1GB, observando la capacidad del sistema para manejar sin errores.
   - **Métricas a Monitorear:** Capacidad de procesamiento, tiempo de respuesta, y utilización del sistema.
4. **Pruebas en la Capa de Procesamiento de Videos:**
   - **Objetivo:** Verificar la capacidad del sistema para manejar cargas altas durante la subida y procesamiento de videos, simulando un evento en vivo con múltiples cargas simultáneas.
   - **Metodología:** Utilizar JMeter para simular múltiples usuarios que suben y procesan videos de diferentes tamaños de manera concurrente.
   - **Métricas a Monitorear:** Throughput, tiempo de respuesta y utilización de recursos (CPU, memoria y disco).
5. **Pruebas en la Capa de Autenticación y Manejo de Usuarios:**
   - **Objetivo:** Evaluar la capacidad del sistema para gestionar un alto número de solicitudes de autenticación y registro de usuarios.
   - **Metodología:** Generar solicitudes masivas a los endpoints `/api/auth/signup` para registro y `/api/auth/login` para autenticación con JMeter.
   - **Métricas a Monitorear:** Throughput de solicitudes atendidas por unidad de tiempo, tiempo de respuesta, y tasa de errores.

#### Esquema de concurrencia

El principal objetivo de las pruebas de ramp-up es identificar cómo se comporta la aplicación durante varios niveles de carga y encontrar los puntos en los cuales su rendimiento comienza a degradarse. Las áreas claves que se evalúan incluyen:

- **Capacidad de Carga:** Determinar hasta qué punto puede aumentar la carga antes de que el sistema falle o su rendimiento se deteriore significativamente.
- **Puntos de Fallo:** Identificar errores producto de la carga que indisponibilizan el sistema.
- **Comportamiento bajo Estrés:** Observar cómo se comporta el sistema bajo una carga continua, especialmente en términos de uso de recursos como CPU, memoria y red.

#### Ratificación de resultados

Todos los escenarios se validarán 3 veces con el fin de evitar sesgos estacionales.

### Parámetros de Configuración

- **Configuración de JMeter:** Se configurarán varios thread groups en JMeter para simular diferentes niveles de carga, desde 100 hasta 1000 usuarios concurrentes.
- **Monitoreo de Rendimiento:** Utilización de AWS y herramientas APM para monitorear la utilización de recursos en tiempo real.

#### Infraestructura Requerida para las Pruebas

- **Instancia de Cómputo:** Amazon EC2, seleccionada por su capacidad para escalar según las necesidades del proyecto.
- **CPU:** Instancias con 8 vCPUs serán utilizadas para las pruebas.
- **Memoria:** 16GB de RAM para asegurar la capacidad de manejo de las aplicaciones y los datos procesados.

Utilizaremos una instancia de cómputo en Amazon EC2, configurada con capacidades adecuadas de CPU, memoria y disco, para ejecutar nuestras pruebas de carga. Esta infraestructura actuará como cliente simulado, generando la carga necesaria para evaluar el rendimiento de nuestra aplicación.


### [Documento E1 - Plan de Análisis de Capacidad]()