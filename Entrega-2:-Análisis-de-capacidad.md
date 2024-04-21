# Entrega 2: Análisis de Capacidad - Migración de una Aplicación Web a la Nube Pública

## Objetivos
* Diseñar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. El resultado debe expresarse en el documento del plan de análisis de capacidad con el que se simula el acceso, la carga, el estrés y la utilización de la aplicación.
* Ejecutar las pruebas de estrés que permitan dimensionar la capacidad de una aplicación y su infraestructura de soporte con base al plan de pruebas.
* Documentar  los resultados obtenidos tras diseñar y ejecutar escenarios de prueba para medir la capacidad máxima que los componentes del sistema de la aplicación web de la International FPV Drone Racing League (IDRL) pueden soportar.

## Herramienta para Análisis de Capacidad

**Herramienta Utilizada: Apache JMeter**
Apache JMeter, una aplicación de código abierto desarrollada en Java, se empleó para efectuar pruebas de estrés en la aplicación web. JMeter simuló peticiones a nivel del protocolo HTTP para representar la carga de cientos de usuarios concurrentemente, proporcionando un análisis detallado de rendimiento y capacidad.

## Entorno de Prueba
El entorno de prueba consistió en:
- **Infraestructura**: Ejecución de contenedores localmente, con pruebas realizadas desde el mismo entorno local.
- **Hardware**: Utilización de un equipo con Apple M1 Pro y 16 GB en Memoria RAM.
- **Red**: Conexión de alta velocidad utilizada para simular accesos concurrentes, sin requerimiento de red para las pruebas locales iniciales.
- **Pruebas con Videos de Tamaño Promedio**: Se evaluó la capacidad de procesamiento y el tiempo de respuesta con cargas de videos entre 5MB. 

## Criterios de Aceptación
Las pruebas de estrés realizadas evaluaron la capacidad de carga, los tiempos de respuesta y la utilización de recursos del sistema, enfocándose en:

- **Capacidad de Procesamiento (Throughput)**: Se midió la cantidad de transacciones que el sistema puede procesar por unidad de tiempo con videos de 5,68MB. 
- **Tiempo de Respuesta (Response Time)**: Se determinó el tiempo promedio que tarda el sistema en responder durante la carga de videos de 5MB.
- **Utilización (Utilization)**: Se observó la ocupación de recursos críticos del sistema, asegurando que el consumo máximo de la CPU no excediera el 70% durante las pruebas de carga pico.

## Resultados de las Pruebas de Carga

### Escenarios de Prueba

#### Escenario 1: Carga de videos
- Se centraron las pruebas en la carga y edición de videos con una relación de aspecto no estándar y duraciones mínimas, evaluando cómo afectan estas condiciones al rendimiento del sistema.
- Los resultados indicaron un throughput satisfactorio y tiempos de respuesta dentro de los límites aceptables para un acuerdo de nivel de servicio.

##### Escenario 2: Consulta de Videos 


### Metodología de las Pruebas
Se utilizaron diversas configuraciones de JMeter para simular diferentes niveles de carga, desde 10 hasta 600 usuarios concurrentes, verificando el rendimiento del sistema en cada escenario.

## Ratificación de Resultados
Los resultados de cada escenario se validaron tres veces para asegurar consistencia y evitar sesgos estacionales.

## Conclusiones
Las pruebas demostraron que la infraestructura actual puede soportar la carga esperada sin sufrir degradación en el rendimiento, cumpliendo con los requisitos del sistema para la International FPV Drone Racing League (IDRL). Se recomienda continuar con el monitoreo y ajuste de la capacidad según sea necesario para futuras expansiones o incrementos en la demanda del usuario.
