# Entrega 3: Análisis de Capacidad - Diseñó e Implementación de una Aplicación Web escalable en la nube publica - Escalabilidad en la capa Web 

## Objetivos
* Diseñar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. El resultado debe expresarse en el documento del plan de análisis de capacidad con el que se simula el acceso, la carga, el estrés y la utilización de la aplicación.
* Ejecutar las pruebas de estrés que permitan dimensionar la capacidad de una aplicación y su infraestructura de soporte con base al plan de pruebas.
* Documentar  los resultados obtenidos tras diseñar y ejecutar escenarios de prueba para medir la capacidad máxima que los componentes del sistema de la aplicación web de la International FPV Drone Racing League (IDRL) pueden soportar.

## Herramienta para Análisis de Capacidad

**Herramienta Utilizada: Apache JMeter**
Apache JMeter, una aplicación de código abierto desarrollada en Java, se empleó para efectuar pruebas de estrés en la aplicación web. JMeter simuló peticiones a nivel del protocolo HTTP para representar la carga de cientos de usuarios concurrentemente, proporcionando un análisis detallado de rendimiento y capacidad.

## Metodología de las Pruebas
Se utilizaron diversas configuraciones de JMeter para simular diferentes niveles de carga, desde 10 hasta 600 usuarios concurrentes, verificando el rendimiento del sistema en cada escenario.

## Entorno de Prueba
El entorno de prueba consistió en:
- **Infraestructura**: Ejecución de contenedores localmente, con pruebas realizadas en instancia de cómputo independiente en la nube. 
- **Hardware**: Utilización de un equipo con Apple M1 Pro y 16 GB en Memoria RAM.
- **Red**: Conexión de alta velocidad utilizada para simular accesos concurrentes, sin requerimiento de red para las pruebas locales iniciales.
- **Pruebas con Videos de Tamaño Promedio**: Se evaluó la capacidad de procesamiento y el tiempo de respuesta con cargas de videos entre 5MB. 
- **Restricciones del Escenario** : Los archivos de video durante las pruebas deben tener una relación de aspecto distinta a 16:9 y una duración mínima especificada.

## Criterios de Aceptación
Las pruebas de estrés realizadas evaluaron la capacidad de carga, los tiempos de respuesta y la utilización de recursos del sistema, enfocándose en:

- **Capacidad de Procesamiento (Throughput)**: Se midió la cantidad de transacciones que el sistema puede procesar por unidad de tiempo con videos de 5,68MB. 
- **Tiempo de Respuesta (Response Time)**: Se determinó el tiempo promedio que tarda el sistema en responder durante la carga de videos de 5MB.
- **Utilización (Utilization)**: Se observó la ocupación de recursos críticos del sistema, asegurando que el consumo máximo de la CPU no excediera el 70% durante las pruebas de carga pico.


# Escenarios de Pruebas y Ejecución de pruebas de Estrés

## Escenario 1: Carga de videos Local
### **Experimento 1:**
### **Experimento 2** 
### **Experimento 3**  
### **Experimento 4**

## Escenario 2: Consulta de Videos Local
### **Experimento 1:**: 
### **Experimento 2:**: 

## Escenario 3: Carga de videos en la Nube
### **Experimento 1:**
### **Experimento 2:**
### **Experimento 3:**



## Escenario 4: Consulta de Videos en la Nube
### **Experimento 1: **
### **Experimento 2:**
### **Experimento 3:**



## Ratificación de Resultados
Los resultados de cada escenario se validaron tres veces para asegurar consistencia y evitar sesgos estacionales.

## Conclusiones







## Documentación Relacionada 
