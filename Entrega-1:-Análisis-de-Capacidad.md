# Entrega 1 - Análisis de Capacidad: Aplicaciones Web Escalables en un Entorno Tradicional

## Objetivos

- Diseñar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. Los resultados se expresarán en el documento del plan de análisis de capacidad, simulando el acceso, la carga, el estrés y la utilización de la aplicación.
- Seleccionar una herramienta para ejecutar las pruebas de estrés que, apoyándose en el plan de pruebas, permitirá dimensionar la capacidad de una aplicación y su infraestructura de soporte.

## Análisis de Capacidad

Para las pruebas de carga, presentamos Apache JMeter como una herramienta de referencia_ [No lo incluiría]`, aunque se puede optar por otros programas como Apache Benchmark, Gatling o Locust, según las preferencias y experiencia. `_Apache JMeter, desarrollado en Java, está diseñado para efectuar pruebas de estrés de aplicaciones web HTTP, simulando la carga que representarían cientos de usuarios en un aplicativo.

[No lo incluiría]Apache Bench (ab) es otra herramienta de prueba de carga simple de usar, adecuada para usuarios principiantes e intermedios, que permite obtener resultados rápidos desde la línea de comandos.

Por restricción del sistema se determina que la capacidad máxima del video a procesar será de 100MB (Definir) y se estima que el tamaño promedio de los videos será de 50MB. 

Las pruebas de estrés evalúan la capacidad de procesamiento, los tiempos de respuesta y la utilización de recursos. Estas métricas son indispensables para diseñar experimentos efectivos y exhaustivos:
- **Capacidad de Procesamiento (Throughput):** Cantidad de trabajo efectuado en un periodo definido de tiempo, como transacciones por minuto. Con un video de un tamaño de 50MB, determinar el número máximo de transacciones por unidad de tiempo del sistema. Con un video del tamaño máximo, determinar el número máximo de transacciones por unidad de tiempo del sistema.    
- **Tiempo de Respuesta (Response Time):** Tiempo que transcurre desde que el usuario envía una transacción hasta que recibe la respuesta completa. El primer set de pruebas con un video de 50MB y el segundo set de pruebas con un video de 100MB. 
- **Utilización (Utilization):** Porcentaje que representa qué tan ocupado se encuentra un recurso (CPU, Mem, I/O, etc) en un momento específico. 

**Escenarios de prueba**
1. Pruebas con un video de tamaño promedio.
2. Pruebas con un video de tamaño máximo.
3. Prueba especial con un video de un tamaño 1GB

**Esquema de concurrencia**
El principal objetivo de las pruebas de ramp-up es identificar cómo se comporta la aplicación durante varios niveles de carga y encontrar los puntos en los cuales su rendimiento comienza a degradarse. Las áreas claves que se evalúan incluyen:

Capacidad de Carga: Determinar hasta qué punto puede aumentar la carga antes de que el sistema falle o su rendimiento se deteriore significativamente.
Puntos de Fallo: Errores producto de la carga que indisponibilizan el sistema.
Comportamiento bajo Estrés: Observar cómo se comporta el sistema bajo una cargacontínuo, especialmente en términos de uso de recursos como CPU, memoria y red.

**Ratificación de resultados**
Todos los escenarios se validarán 3 veces con el fin evitar sesgos estacionales. 

Las pruebas de estrés deben responder a interrogantes como: ¿la aplicación responde rápidamente? ¿cuál es el volumen de usuarios que puede atender la aplicación con la infraestructura que actualmente la soporta?

## Diseño de la Carga Efectiva

1. **Entorno de Prueba:** Identificar las características y limitaciones de la infraestructura donde se despliega la aplicación en producción.
2. **Criterios de Aceptación:** Definir los objetivos y restricciones en tiempo de respuesta, rendimiento y utilización de recursos.
3. **Escenarios de Prueba:** Reconocer escenarios clave, determinar la variabilidad entre servicios representativos y cómo simularla.
4. **Parámetros de Configuración:** Preparar el entorno de prueba, las herramientas y los recursos necesarios para ejecutar cada estrategia.
5. **Escenarios Clave:** Identificar dos escenarios clave para llevar a cabo pruebas de carga en las próximas entregas.
6. **Herramienta de Pruebas de Carga:** Indicar la herramienta que se empleará para las pruebas de carga y describir las capacidades de la infraestructura requerida para su ejecución.

## Plan de Análisis de capacidad 

El plan de análisis de capacidad para la aplicación web desarrollada para la **International FPV Drone Racing League (IDRL)**. La aplicación permite a los pilotos de drones subir videos de carreras, votar por los videos favoritos y visualizar una tabla de posiciones. El objetivo del análisis de capacidad es garantizar que la aplicación pueda soportar la carga esperada de usuarios y operaciones sin degradar su rendimiento.

## Herramientas de Prueba de Carga

Para las pruebas de carga, se utilizarán las siguientes herramientas:
- **Apache JMeter:** Herramienta de código abierto desarrollada en Java, diseñada para pruebas de estrés de aplicaciones web HTTP. Se utilizará para simular la carga de cientos de usuarios en la aplicación.
- **Apache Bench (ab):** Herramienta simple de prueba de carga para servicios basados en web, adecuada para usuarios principiantes e intermedios. Se utilizará para obtener resultados rápidos de las pruebas de carga.

## Métricas Clave

Las pruebas de estrés evaluarán las siguientes métricas clave:
- **Capacidad de Procesamiento (Throughput):** Cantidad de trabajo efectuado en un periodo definido de tiempo, como transacciones por minuto.
- **Tiempo de Respuesta (Response Time):** Tiempo que transcurre desde que el usuario envía una transacción hasta que recibe la respuesta completa.
- **Utilización (Utilization):** Porcentaje que representa qué tan ocupado se encuentra un recurso (CPU, Memoria, I/O, etc) en un momento específico.

## Escenarios de Prueba

Se diseñarán escenarios de prueba que simularán las operaciones típicas de los usuarios en la aplicación, incluyendo:
1. **Registro de Usuarios:** Simulación de múltiples usuarios registrándose en la aplicación simultáneamente.
2. **Subida y Edición de Videos:** Simulación de la carga de videos por parte de los usuarios y el procesamiento asíncrono para la edición de los videos.
3. **Votación Pública:** Simulación de múltiples usuarios votando por los videos al mismo tiempo.
4. **Visualización de la Tabla de Posiciones:** Simulación del acceso concurrente de usuarios a la tabla de posiciones.

## Configuración del Entorno de Prueba

El entorno de prueba se configurará con las siguientes especificaciones:
- **Infraestructura de Prueba:** Instancia de cómputo en Amazon EC2, con capacidades de CPU, memoria y disco adecuadas para simular la carga de usuarios.
- **Configuración de JMeter y Apache Bench:** Ajustes en las herramientas para reflejar el número de usuarios simultáneos, el tiempo de espera entre peticiones y otros parámetros relevantes para las pruebas.

## Ejecución de Pruebas y Análisis de Resultados

Las pruebas se ejecutarán según los escenarios definidos, y se recopilarán los datos de las métricas clave. Se analizarán los resultados para determinar:
- El rendimiento de la aplicación bajo diferentes niveles de carga.
- Los cuellos de botella y limitaciones en la infraestructura y la aplicación.
- Las áreas de mejora para optimizar el rendimiento y la escalabilidad de la aplicación.

