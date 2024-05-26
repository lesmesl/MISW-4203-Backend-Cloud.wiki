Entrega 5: Análisis de Capacidad - Despliegue en PaaS ‐ Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública

## Objetivos

* Diseñar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. El resultado debe expresarse en el documento del plan de análisis de capacidad con el que se simula el acceso, la carga, el estrés y la utilización de la aplicación.
* Ejecutar las pruebas de estrés que permitan dimensionar la capacidad de una aplicación y su infraestructura de soporte con base al plan de pruebas.
* Ejecutar pruebas de estrés de la aplicación Desplegada en PaaS. 


## Herramienta para Análisis de Capacidad

- **Herramienta Utilizada**: Apache JMeter
  - Utilizamos Apache JMeter para generar solicitudes HTTP que simularon la carga de usuarios concurrentes. Esto proporcionó una evaluación clara del rendimiento y capacidad de la aplicación bajo una alta demanda, permitiendo un análisis comparativo exhaustivo del rendimiento y capacidad antes y después de implementar las optimizaciones de escalabilidad.

## Metodología de las Pruebas

- Se utilizaron diversas configuraciones de JMeter para simular cargas de 12 usuarios concurrentes, empleando las configuraciones similares para el escenario escogido  al igual que en las Entregas 2 y 3, asegurando consistencia en el análisis de los resultados.

## Entorno de Prueba

- **Infraestructura**: Los contenedores se ejecutaron localmente, mientras las pruebas se realizaron en una instancia de cómputo independiente en la nube. 
- **Hardware**: Empleamos un Apple M1 Pro con 16 GB de RAM, además de una instancia en la nube. 
- **Red**: Conexión de alta velocidad utilizada para simular accesos concurrentes.
- **Pruebas con Videos de Tamaño Promedio**: Se evaluó la capacidad de procesamiento y el tiempo de respuesta con cargas de videos entre 5MB, junto con optimizaciones de escalabilidad.
- **Restricciones del Escenario**:  El archivo de video procesado debía tener una relación de aspecto diferente a 16:9 y una duración superior a 20 segundos, el límite de la plataforma.

## Infraestructura Requerida para la Ejecución de las Pruebas de Estrés

Utilizamos una instancia de cómputo independiente de la cuenta y proyecto de Google Cloud Platform (GCP). Recomendamos utilizar los recursos disponibles en AWS Academy Learner Lab para evitar el bloqueo de la cuenta de GCP debido a malas prácticas de uso. Configuramos una instancia de cómputo ajustada a los requisitos del plan de pruebas.


## Criterios de Aceptación

Las pruebas de estrés realizadas evaluaron la capacidad de carga, los tiempos de respuesta y la utilización de recursos del sistema, enfocándose en:

- **Capacidad de Procesamiento (Throughput)**: Se midió el número de transacciones por unidad de tiempo con videos de 5,68 MB.
- **Tiempo de Respuesta (Response Time)**: Se calculó el tiempo promedio de respuesta durante la carga de videos de 5 MB.
- **Utilización (Utilization)**: Se observó la ocupación de recursos críticos del sistema,  monitoreamos el uso de recursos críticos para asegurar el consumo de CPU durante las pruebas de carga máxima.

### Pruebas de Estrés sobre el Modelo de Despliegue

Ejecutamos pruebas de carga para cada escenario delimitado en el plan de pruebas. Ajustamos y configuramos la aplicación para asegurarnos de que los experimentos ejercieran estrés sobre la aplicación y su infraestructura. Utilizamos herramientas de monitoreo para verificar los componentes relevantes como procesador, memoria, disco y red.

Los resultados de las pruebas de estrés se documentaron con gráficas que ilustran el comportamiento del sistema a medida que se incrementa el número de usuarios virtuales hasta llegar al punto de degradar completamente el rendimiento del sistema. Presentamos el análisis de resultados y conclusiones, consolidando los valores obtenidos en una tabla, por ejemplo, el número máximo de archivos procesados por unidad de tiempo y el número de usuarios atendidos por unidad de tiempo.

### Identificación de Cuellos de Botella

Identificamos los cuellos de botella que afectan el desempeño de la aplicación, evaluando la capacidad de los componentes y servicios de nube integrados en la solución.


# Escenarios de Pruebas y Ejecución de Pruebas de Estrés

## Escenario 1: Carga de Videos Local

### Archivo JMX para JMeter

### Experimento 1
- **Configuración de Concurrencia**:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Ilustración de Resultados**:
- **Conclusiones**:

### Experimento 2
- **Configuración de Concurrencia**:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Ilustración de Resultados**:
- **Conclusiones**:

### Experimento 3
- **Configuración de Concurrencia**:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Ilustración de Resultados**:
- **Conclusiones**:

### Experimento 4
- **Configuración de Concurrencia**:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Ilustración de Resultados**:
- **Conclusiones**:

## Escenario 2: Consulta de Videos Local

### Archivo JMX para JMeter

### Experimento 1
- **Configuración de Concurrencia**:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Ilustración de Resultados**:
- **Conclusiones**:

### Experimento 2
- **Configuración de Concurrencia**:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Ilustración de Resultados**:
- **Conclusiones**:

## Escenario 3: Carga de Videos en la Nube

### Archivo JMX para JMeter

* [Archivo JMX para JMeter](https://uniandes-my.sharepoint.com/:u:/g/personal/i_sinning_uniandes_edu_co/ERDaEjy1PPNJuyncFd8P0VgBHHd7WUsKvweJbnYV7PjZ_Q?e=oUrpUg)

### Experimento 1
- **Configuración de Concurrencia**:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Ilustración de Resultados**:
- **Conclusiones**:

### Experimento 2
- **Configuración de Concurrencia**:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Ilustración de Resultados**:
- **Conclusiones**:

### Experimento 3
- **Configuración de Concurrencia**:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Ilustración de Resultados**:
- **Conclusiones**:

## Escenario 4: Consulta de Videos en la Nube

### Archivo JMX para JMeter

### Experimento 1
- **Configuración de Concurrencia**:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Ilustración de Resultados**:
- **Conclusiones**:

### Experimento 2
- **Configuración de Concurrencia**:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Ilustración de Resultados**:
- **Conclusiones**:

### Experimento 3
- **Configuración de Concurrencia**:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Ilustración de Resultados**:
- **Conclusiones**:

## Ratificación de Resultados
Los resultados de cada escenario se validaron tres veces para asegurar consistencia y evitar sesgos estacionales.

## Análisis de Resultados y Conclusiones Entrega 5

### Conclusión del Ejercicio de Pruebas en Escenario 1 y 2:
- **Throughput**:
- **Tiempo de Respuesta**:
- **Utilización**:
- **Número máximo de archivos procesados por unidad de tiempo**:
- **Número de usuarios atendidos por unidad de tiempo**:
- **Cuellos de botella que afectan el desempeño de la aplicación**:
- **Cuántas transacciones soporta la instancia de base de datos seleccionada**:
- **Cuantas transacciones para cada componente o servicio de nube que integra la solución en la entrega vigente**:

## Sustentación de Pruebas Entrega 5
- **Video de Escenario 1**
- **Video de Escenario 2**

## Análisis Comparativo Entrega 2, Entrega 3, Entrega 4, y Entrega 5

### Resultados Generales de la Entrega 2: Análisis de Capacidad - Migración de una Aplicación Web a la Nube Pública

### Resultados Generales de la Entrega 3: Análisis de Capacidad - Diseño e Implementación de una Aplicación Web Escalable en la Nube

### Resultados Generales de la Entrega 4: Análisis de Capacidad - Escalabilidad en Backend 

### Resultados Generales de la Entrega 5: Análisis de Capacidad - Despliegue en Google Cloud Run

### Comparación entre la Entrega 2, Entrega 3, Entrega 4, y Entrega 5
Al comparar los resultados obtenidos en las cuatro entregas, se destacan varias mejoras clave:

#### Conclusión del Ejercicio de Pruebas en Escenario 1 y 2 en las 4 Entregas:

- **Throughput**:
  - Entrega 2:
  - Entrega 3:
  - Entrega 4:
  - Entrega 5:
  
- **Tiempo de Respuesta**:
  - Entrega 2:
  - Entrega 3:
  - Entrega 4:
  - Entrega 5:

- **Utilización**:
  - Entrega 2:
  - Entrega 3:
  - Entrega 4:
  - Entrega 5:

- **Número máximo de archivos procesados por unidad de tiempo**:
  - Entrega 2:
  - Entrega 3:
  - Entrega 4:
  - Entrega 5:

- **Número de usuarios atendidos por unidad de tiempo**:
  - Entrega 2:
  - Entrega 3:
  - Entrega 4:
  - Entrega 5:

- **Cuellos de botella que afectan el desempeño de la aplicación**:
  - Entrega 2:
  - Entrega 3:
  - Entrega 4:
  - Entrega 5:

- **Cuántas transacciones soporta la instancia de base de datos seleccionada**:
  - Entrega 2:
  - Entrega 3:
  - Entrega 4:
  - Entrega 5:

- **Cuantas transacciones para cada componente o servicio de nube que integra la solución en la entrega vigente**:
  - Entrega 2:
  - Entrega 3:
  - Entrega 4:
  - Entrega 5:
