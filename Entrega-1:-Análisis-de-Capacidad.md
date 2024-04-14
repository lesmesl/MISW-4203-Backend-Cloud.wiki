# Entrega 1 - Análisis de Capacidad: Aplicaciones Web IDRL Escalables en un Entorno Tradicional

## Objetivos

- **Diseñar escenarios de prueba** que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. El resultado debe expresarse en este documento del plan de análisis de capacidad, simulando el acceso, la carga, el estrés y la utilización de la aplicación.
- **Seleccionar una herramienta para ejecutar las pruebas de estrés** que permitirán, apoyándose en el plan de pruebas, dimensionar la capacidad de una aplicación y su infraestructura de soporte.

## Análisis de Capacidad

El plan de análisis de capacidad busca garantizar que la aplicación web, desarrollada para la International FPV Drone Racing League (IDRL), soporte la carga esperada sin sufrir degradación en su rendimiento.

Para las pruebas de carga, el sistema establece que la capacidad máxima del video a procesar será de 100MB, mientras que el tamaño promedio de los videos oscilará entre 5,68MB y 23,6MB.

### Herramienta para Análisis de Capacidad

**Herramienta Seleccionada:** Apache JMeter

Apache JMeter, desarrollada en Java como una aplicación de código abierto, efectúa pruebas de estrés en aplicaciones web HTTP. JMeter simula peticiones a nivel del protocolo HTTP, lo que facilita la representación de la carga de cientos de usuarios en una aplicación. Esta herramienta fue seleccionada por su capacidad para simular múltiples tipos de solicitudes y transacciones de manera simultánea, proporcionando análisis detallados de rendimiento y capacidad.

### Entorno de Prueba

El entorno de prueba incluye:
- **Infraestructura:** Inicialmente: Los contenedores se ejecutarán localmente y las pruebas se realizarán desde el mismo entorno local. 
- **Hardware:** Equipo de uno de los miembros del equipo: Apple M1 Pro 16 GB en Memoria RAM. 
- **Red:** Conectividad de alta velocidad para simular accesos concurrentes sin cuellos de botella de red. Cabe anotar que las primeras pruebas locales NO requerirán de red. 

### Criterios de Aceptación

Las pruebas de estrés evaluarán activamente la capacidad de procesamiento, los tiempos de respuesta y la utilización de recursos del sistema. Estas métricas resultan críticas para diseñar y ejecutar experimentos que sean efectivos y exhaustivos:

- **Capacidad de Procesamiento (Throughput):** Esta métrica mide la cantidad de trabajo que el sistema puede procesar en un periodo definido, como transacciones por minuto. El sistema determinará el número máximo de transacciones que puede manejar por unidad de tiempo con videos de de 5,68MB ([video_audio_drones.mp4](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/video_audio_drones.mp4)) el cuál se determina será el tamaño promedio para las pruebas de carga promedio y un video de 23,6MB [video_sin_audio_alargado.mp4](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/video_sin_audio_alargado.mp4) para una prueba más exhaustiva. En un ambiente local se determinará cuál es la capacidad máxima soportada por el sistema para procesar correctamente videos promedio, con esta información de base, se re-ejecutará la prueba con el video de 23,6MB. 
- **Tiempo de Respuesta (Response Time):** Mide el intervalo desde que el usuario inicia una transacción hasta que el sistema entrega una respuesta completa. Las pruebas se realizarán en dos series: una con videos de tamaño entre 5MB y 24MB. Esta prueba busca determinar un tiempo promedio de respuesta que permita generar acuerdos de nivel de servicio. 
- **Utilización (Utilization):** Esta métrica indica el porcentaje de ocupación de recursos críticos del sistema como la CPU, memoria y operaciones de entrada/salida, en un momento dado. Un consumo máximo de la CPU del sistema no excederá el 70% de su capacidad durante las pruebas de carga pico, asegurando capacidad suficiente para escalar eficientemente sin comprometer el rendimiento.

### Diseño de la Carga Efectiva

#### Escenarios de prueba

1. **Pruebas con un video de tamaño promedio:**
   - **Objetivo:** Evaluar la capacidad de procesamiento, el tiempo de respuesta y la utilización con videos de 5MB y 24MB.
   - **Metodología:** Cargar videos de 5MB y 24MB.en la plataforma para medir tiempos de carga y procesamiento.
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

- **Configuración de JMeter:** Se configurarán varios thread groups en JMeter para simular diferentes niveles de carga, desde 50 hasta 200 usuarios concurrentes. (Previamente se validó el sistema localmente y se encontró que según la configuración de concurrencia el sistema tiene puntos de fallo)
- **Monitoreo de Rendimiento:** Validación con las herramientas del sistema y Jmeter


### [Documento E1 - Plan de Análisis de Capacidad.pdf](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/14972139/E1.-.Plan.de.Analisis.de.Capacidad.pdf)
