# Entrega 4: Análisis de Capacidad - Escalabilidad en el Backend Diseño e Implementación de Una Aplicación Web Escalable en la Nube Pública 

## Objetivos

* Diseñar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. El resultado debe expresarse en el documento del plan de análisis de capacidad con el que se simula el acceso, la carga, el estrés y la utilización de la aplicación.
* Ejecutar las pruebas de estrés que permitan dimensionar la capacidad de una aplicación y su infraestructura de soporte con base al plan de pruebas.
* Ejecutar pruebas de estrés de la aplicación tanto para los servidores web como para los procesos que ejecutan trabajos en batch (workers).


## Herramienta para Análisis de Capacidad

- **Herramienta Utilizada**: Apache JMeter
  - Utilizamos Apache JMeter para generar solicitudes HTTP que simularon la carga de hasta 600 usuarios concurrentes. Esto proporcionó una evaluación clara del rendimiento y capacidad de la aplicación bajo una alta demanda, permitiendo un análisis comparativo exhaustivo del rendimiento y capacidad antes y después de implementar las optimizaciones de escalabilidad.

## Metodología de las Pruebas

- Se utilizaron diversas configuraciones de JMeter para simular cargas de 10 a 600 usuarios concurrentes, empleando las mismas configuraciones de las Entregas 2 y 3, asegurando consistencia en el análisis de los resultados.

## Entorno de Prueba

- **Infraestructura**: Los contenedores se ejecutaron localmente, mientras las pruebas se realizaron en una instancia de cómputo independiente en la nube. 
- **Hardware**: Empleamos un Apple M1 Pro con 16 GB de RAM, además de una instancia en la nube. 
- **Red**: Conexión de alta velocidad utilizada para simular accesos concurrentes.
- **Pruebas con Videos de Tamaño Promedio**: Se evaluó la capacidad de procesamiento y el tiempo de respuesta con cargas de videos entre 5MB, junto con optimizaciones de escalabilidad.
- **Restricciones del Escenario**:  El archivo de video procesado debía tener una relación de aspecto diferente a 16:9 y una duración superior a 20 segundos, el límite de la plataforma.

## Criterios de Aceptación

Las pruebas de estrés realizadas evaluaron la capacidad de carga, los tiempos de respuesta y la utilización de recursos del sistema, enfocándose en:

- **Capacidad de Procesamiento (Throughput)**: Se midió el número de transacciones por unidad de tiempo con videos de 5,68 MB.
- **Tiempo de Respuesta (Response Time)**: Se calculó el tiempo promedio de respuesta durante la carga de videos de 5 MB.
- **Utilización (Utilization)**: Se observó la ocupación de recursos críticos del sistema,  monitoreamos el uso de recursos críticos para asegurar que el consumo de CPU no excediera el 35% durante las pruebas de carga máxima.

## Escenarios de Pruebas y Ejecución de Pruebas de Estrés

### Escenario 1: Carga de videos Local

- [**Archivo JMX para JMeter**](https://uniandes-my.sharepoint.com/:u:/g/personal/i_sinning_uniandes_edu_co/ERDaEjy1PPNJuyncFd8P0VgBHHd7WUsKvweJbnYV7PjZ_Q?e=oUrpUg)

Videos de sustentación:

* [SustentacionAnalisisCapacidad_CargaVideos_Parte1.mov](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EfO3KAqFZB9KuwdnBx0XNKwBlMcj0RLPwjHr4Birxz4MeQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=ixZAxd)

* [SustentacionAnalisisCapacidad_Parte2.mov](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/ERaiiTirk0BMsLoT5Q_f_jkByd6NYkNR1KA6AmzdXmfA6Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=gSir7c)

* [SustentacionAnalisisCapacidad_Parte3.mov](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EYZ1f2PteedHp2krJeCvAzQBR-zccGvViWyAVuvqYfH57w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=7DhVQr)

En la entrega anterior se ubicó en el escenario 1 experimento 4 una configuración de concurrencia de 12 peticiones por segundo como escenario de borde para la creación de archivos. Teniendo en cuenta las modificaciones realizadas en esta entrega:

- Despliegue: Creación de un grupo de instancia para el worker con escalamiento en función del uso de CPU del cluster
- Modificación del pool de conexiones hacia CloudSQL

Se determina que se partirá del experimento 4 del escenario 1 de la entrega pasada para validar el procesamiento de los videos por parte de la solución. 

- **Configuración de Concurrencia**:

<img width="233" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/e5509a93-dacd-4711-9274-acd611f7f038">

- **Tiempo de Respuesta**:

<img width="832" alt="Pasted Graphic 14" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/3eebcd86-1b2c-4de6-9079-f166c4078811">


- **Ilustración de Resultados**:

<img width="973" alt="Pasted Graphic 19" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/bff3b89d-09f7-4544-ad7c-241f99f68470">


- **Comportamiento de escalado en el cluster**:

<img width="1000" alt="Pasted Graphic 11" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/b6fd86e1-2f0c-4f2a-a2e6-a3091c3d881f">

<img width="992" alt="Pasted Graphic 12" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/af848630-0918-4dcb-8b17-9e68479e38e9">

- **Conclusiones**:

Las modificaciones en el deployment permitieron que la solución prodesar 6,46 videos por minuto vez el cluster dispuso su máxima capacidad de 3 instancias en paralelo.  Esta medida de procesamiento es 241% más alta que la solución sin escalamiento de la entrega número 2 que se ubicaba en 2,68 videos por minuto. 

Sobre la misma ejecución de las pruebas, se determinó configurar la capacidad máxima del cluster en 1, esto es pasando de 3 a 1, y validamos la rata de procesamiento de videos y se encontró que la capacidad era de aproximadamente 2,26 videos por minuto (la tercera parte).  Esta medición tiene sentido ya que se espera que un cluster de 3 nodos en paralelo ejecutando el worker procese cerca de 3 veces más video por minuto que un cluster que tenga únicamente 1 nodo.  

* Se recomienda ver el video de sustentación parte 3: [Video Sustentación Entrega 4 Parte 3](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EYZ1f2PteedHp2krJeCvAzQBR-zccGvViWyAVuvqYfH57w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=7DhVQr)


## Ratificación de Resultados

Los resultados de cada escenario se validaron tres veces para asegurar consistencia y evitar sesgos estacionales.

## Análisis de Resultados y Conclusiones Entrega 4

### Conclusión del ejercicio de pruebas en escenario:

- **Throughput**: Durante las pruebas de estrés, la aplicación mostró un throughput máximo notable, procesando hasta 6.46 videos por minuto cuando el cluster operaba con su máxima capacidad de tres instancias en paralelo. Este resultado representa un aumento del 241% en comparación con la entrega anterior, donde el throughput era de 2.68 videos por minuto con una sola instancia.
- **Tiempo de Respuesta**:El tiempo de respuesta promedio fue de 10359 milisegundos, con picos que alcanzaron hasta 38740 milisegundos bajo condiciones de carga máxima. Esta variabilidad destaca la necesidad de ajustes continuos en la configuración de la infraestructura para manejar picos de demanda de manera más efectiva.
- **Utilización**:La utilización del CPU mostró un incremento significativo durante las pruebas, alcanzando hasta el 269.28% de la capacidad configurada. Este sobreuso indica que, bajo las condiciones de prueba actuales, la infraestructura existente podría ser insuficiente para cargas de trabajo aún mayores, señalando un potencial cuello de botella.
- **Número máximo de archivos procesados por unidad de tiempo**:El número máximo de archivos procesados por unidad de tiempo fue de aproximadamente 6.46 videos por minuto, lo cual fue validado durante la fase de carga máxima del cluster con tres instancias activas.
- **Número de usuarios atendidos por unidad de tiempo**:La configuración actual permitió manejar hasta 12 usuarios concurrentes efectivamente, aunque con tiempos de respuesta que podrían mejorarse. 
- **Cuellos de botella que afectan el desempeño de la aplicación**:Se identificaron varios cuellos de botella, especialmente en la gestión de la base de datos y el manejo de la carga en la infraestructura del servidor. La capacidad de la instancia de base de datos necesita ser evaluada para soportar un mayor número de transacciones simultáneas sin degradar el rendimiento.
- **Cuántas transacciones soporta la instancia de base de datos seleccionada**:Las pruebas indicaron que la instancia de base de datos actual puede manejar hasta un cierto límite antes de que el rendimiento comience a degradarse notablemente, especialmente durante los picos de carga donde el número de transacciones simultáneas aumenta significativamente.
- **Cuantas transacciones para cada componente o servicio de nube que integra la solución en la entrega vigente**:Cada componente, desde la instancia de base de datos hasta el servicio de autoscaling y el balanceador de carga, fue capaz de manejar las transacciones dentro de las expectativas configuradas, aunque se observó una capacidad máxima antes de que se iniciara el autoscaling. El balanceador de carga y el autoscaler respondieron adecuadamente bajo estrés, aunque se recomienda aumentar la capacidad de estos servicios para futuras pruebas y eventual escalabilidad en producción.

Nota Final:
No fue necesario repetir todo el pool de pruebas debido a que el escenario más exigente fue el de carga de videos, en el que la aplicación funcionó adecuadamente y se centró en validar el incremento en la tasa de procesamiento de archivos. Esto demuestra que los ajustes realizados han mejorado significativamente la capacidad y el rendimiento de la aplicación bajo cargas extremas, preparándola mejor para escenarios de uso real en un entorno competitivo y de alto tráfico como lo es el de las carreras de drones FPV.

## Sustentación de Pruebas Entrega 4

* [SustentacionAnalisisCapacidad_CargaVideos_Parte1.mov](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EfO3KAqFZB9KuwdnBx0XNKwBlMcj0RLPwjHr4Birxz4MeQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=ixZAxd)

* [SustentacionAnalisisCapacidad_Parte2.mov](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/ERaiiTirk0BMsLoT5Q_f_jkByd6NYkNR1KA6AmzdXmfA6Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=gSir7c)

* [SustentacionAnalisisCapacidad_Parte3.mov](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EYZ1f2PteedHp2krJeCvAzQBR-zccGvViWyAVuvqYfH57w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=7DhVQr)

## Análisis Comparativo Entrega 2, Entrega 3, y Entrega 4

#### Resultados Generales de la Entrega 2: Análisis de Capacidad - Migración de una Aplicación Web a la Nube Pública

La Entrega 2 se centró en la migración de una aplicación web a la nube pública, evaluando principalmente la capacidad de procesamiento, tiempos de respuesta y utilización de recursos bajo diferentes niveles de carga. Utilizando Apache JMeter, se simularon cargas de hasta 600 usuarios concurrentes. La infraestructura consistía en contenedores ejecutados localmente y en la nube, utilizando un equipo Apple M1 Pro. Las pruebas mostraron tiempos de respuesta medios de 19,305 ms y un throughput de 3 transacciones por segundo para la creación de tareas, con una utilización que no excedió el 70% en condiciones de carga máxima.

#### Resultados Generales de la Entrega 3: Análisis de Capacidad - Diseño e Implementación de una Aplicación Web Escalable en la Nube

La Entrega 3 avanzó en la implementación de escalabilidad en la capa web, mejorando significativamente la infraestructura para soportar cargas más altas eficientemente. También con JMeter, se mantuvieron configuraciones similares pero con la aplicación ahora capaz de escalar dinámicamente. Los resultados fueron sobresalientes con tiempos de respuesta estabilizados a 10.3 segundos bajo cargas de hasta 50 transacciones por segundo, throughput mejorado y una utilización del CPU que nunca excedió el 35%. Esto refleja una mejora notable en la gestión de la escalabilidad y el rendimiento bajo cargas elevadas.

#### Resultados Generales de la Entrega 4: Análisis de Capacidad - Escalabilidad en el Backend Diseño e Implementación de Una Aplicación Web Escalable en la Nube Pública

En la Entrega 4, se abordó el Escenario 1: Carga de videos Local, partiendo de la configuración de concurrencia establecida en el experimento 4 de la entrega anterior, que consistía en 12 peticiones por segundo. Las mejoras implementadas en esta entrega incluyeron la creación de un grupo de instancias para el worker, cuyo escalado se ajustó en función del uso de CPU del cluster, y la modificación del pool de conexiones hacia CloudSQL.

Estos cambios estructurales permitieron una optimización significativa en el procesamiento de videos. Con la configuración del cluster en su máxima capacidad de tres instancias, la solución logró procesar 6.46 videos por minuto, lo cual representa un aumento del 241% en comparación con los 2.68 videos por minuto procesados en la entrega sin escalado.

Al evaluar la capacidad del cluster ajustado a una sola instancia, se observó una tasa de procesamiento de aproximadamente 2.26 videos por minuto, lo cual es coherente con las expectativas, dado que un cluster de tres nodos en paralelo se esperaría que procese cerca de tres veces más videos por minuto que uno con una sola instancia. Estos resultados no solo validan las mejoras en el rendimiento y la eficiencia de la aplicación bajo cargas elevadas, sino que también demuestran la efectividad del escalado dinámico para adaptarse a las demandas fluctuantes de procesamiento.


### Comparación entre la Entrega 2, Entrega 3, y Entrega 4

Al comparar los resultados obtenidos en las tres entregas, se destacan varias mejoras clave:

### Conclusión del ejercicio de pruebas en escenario 1 y 2 en las 3 entregas:

- **Throughput**:
  - **Entrega 2**
  - **Entrega 3**
  - **Entrega 4**
- **Tiempo de Respuesta**:
  - **Entrega 2**
  - **Entrega 3**
  - **Entrega 4**
- **Utilización**:
  - **Entrega 2**
  - **Entrega 3**
  - **Entrega 4**
- **Número máximo de archivos procesados por unidad de tiempo**:
  - **Entrega 2**
  - **Entrega 3**
  - **Entrega 4**
- **Número de usuarios atendidos por unidad de tiempo**:
  - **Entrega 2**
  - **Entrega 3**
  - **Entrega 4**
- **Cuellos de botella que afectan el desempeño de la aplicación**:
  - **Entrega 2**
  - **Entrega 3**
  - **Entrega 4**
- **Cuántas transacciones soporta la instancia de base de datos seleccionada**:
  - **Entrega 2**
  - **Entrega 3**
  - **Entrega 4**
- **Cuantas transacciones para cada componente o servicio de nube que integra la solución en la entrega vigente**:
  - **Entrega 2**
  - **Entrega 3**
  - **Entrega 4**