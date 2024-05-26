Entrega 5: Análisis de Capacidad - Despliegue en PaaS ‐ Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública

## Objetivos

* Diseñar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. El resultado debe expresarse en el documento del plan de análisis de capacidad con el que se simula el acceso, la carga, el estrés y la utilización de la aplicación.
* Ejecutar las pruebas de estrés que permitan dimensionar la capacidad de una aplicación y su infraestructura de soporte con base al plan de pruebas.
* Ejecutar pruebas de estrés de la aplicación Desplegada en PaaS. 

## Herramienta para Análisis de Capacidad

- **Herramienta Utilizada**: Apache JMeter
  - Utilizamos Apache JMeter para generar solicitudes HTTP que simularon la carga de usuarios concurrentes. Esto proporcionó una evaluación clara del rendimiento y capacidad de la aplicación bajo una alta demanda, permitiendo un análisis comparativo exhaustivo del rendimiento y capacidad antes y después de implementar las optimizaciones de escalabilidad.


## Metodología de las Pruebas
- Se utilizaron diversas configuraciones de JMeter para simular cargas de  usuarios concurrentes, empleando las configuraciones similares para el escenario escogido al igual que en las Entregas 2 y 3, asegurando consistencia en el análisis de los resultados.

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

## Escenario 1: Carga de Videos en la Nube

### Archivo JMX para JMeter

[Archivo JMX para JMeter](https://uniandes-my.sharepoint.com/:u:/g/personal/i_sinning_uniandes_edu_co/ERDaEjy1PPNJuyncFd8P0VgBHHd7WUsKvweJbnYV7PjZ_Q?e=oUrpUg)

### Experimento 1
- **Configuración de Concurrencia**:
<img width="222" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/85abf649-14dd-4f61-9958-f81014672c0b">


- **Throughput** y Tiempo de respuesta

<img width="755" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/2c630e66-107a-46ed-a249-1e0d63775408">


- **Ilustración de Resultados**:

<img width="749" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/1ca27355-8899-4114-b17a-a2f78f4ce71c">


- **Conclusiones**:
Gracias al nuevo deployment se evidenciaron mejoras significativas en los tiempos de respuesta y el throughput del API. Con relación al procesamiento de los archivos 4.42 archivos por minuto lo cuál representa una reducción cercana al 30% respecto al deployment anterior. 

### Experimento 2
- **Configuración de Concurrencia**:
<img width="231" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/316eb99f-bd74-4deb-92bf-34569bfe2718">

- **Tiempo de Respuesta**:
<img width="756" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/accb6ebb-942f-4730-887d-364b346fad1b">

- **Ilustración de Resultados** - **Throughput**::

<img width="756" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/4ff0338d-d6bc-4894-bcf6-8f15e3cde112">


- **Conclusiones**:
El throughput se duplicó con respecto al experimento número 1 y los tiempos promedio se mantuvieron similares. Con relación al procesamiento de los archivos se mantuvo la medida del primer experimento. 

### Experimento 3
- **Configuración de Concurrencia**:
<img width="232" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/a9fa0007-f41b-4a16-882b-4b0e667daffb">

- **Throughput** **Ilustración de Resultados**:

<img width="765" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/b572a48a-251c-4e31-864d-8109cf766e32">


- **Tiempo de Respuesta**:

<img width="833" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/b57791fc-d3f9-4eab-aa3d-8b0a9886d0cb">


- **Conclusiones**:
El incremento de la carga generó errores inferiores al 2% respecto al total de peticiones, así mismo se impactó negativamente el tiempo de respuesta del api y el throughput. Con respecto a la rata de procesamiento de archivos encontramos que se redujo en un 7% ubicándose en 4.1 archivos por minuto. 

## Escenario 2: Consulta de Videos en la Nube

* [Archivo JMX para JMeter](https://uniandes-my.sharepoint.com/:u:/g/personal/i_sinning_uniandes_edu_co/EZ2kWETHYHxIhrwweDltgeABjyEt1dzDhBzkdG0q0GQ8iQ?e=5BX7pk)

### Experimento 1
- **Configuración de Concurrencia**:
<img width="249" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/ec216a82-4ad9-448f-a572-50bf73669395">

- **Throughput** - **Ilustración de Resultados**:

<img width="975" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/01e2b7e7-b7ad-4000-89a0-396427d4a8c9">


- **Tiempo de Respuesta**:
<img width="967" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/fb4948fa-b33c-4e7a-957a-42de6a1a579c">


- **Conclusiones**:
Con respecto a las pruebas de este escenario en la entrega 3, se encuentra un impacto positivo en términos de throughput pasando de 4.2 a 9.2 por segundo. Así mismo el tiempo de respuesta se redujo a la mitad.  Vale la pena mencionar que la base de datos cuenta con un número de registros similar que oscila los 3K registros.

### Experimento 2
- **Configuración de Concurrencia**:


- **Throughput** - **Ilustración de Resultados**: 
<img width="969" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/f92836e2-0e84-4b58-a417-34f1e2feb8ea">

- **Tiempo de Respuesta**:
<img width="969" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/98a29844-5c69-4396-b592-a72b4c800142">


- **Conclusiones**:
El throughput se mantuvo respecto al experimento anterior sin embargo los tiempos de respuesta aumentaron en mas de un 100%. Es importante destacar que NO se generó el cuello de botella de la entrega número 3. 

### Experimento 3
- **Configuración de Concurrencia**:
<img width="230" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/fb7f8d06-cc9b-4319-ada3-492f3984ed59">


- **Throughput** - **Ilustración de Resultados**:
<img width="976" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/9564b746-fe91-4528-a0e2-3eed423b2140">

- **Tiempo de Respuesta**:
<img width="1186" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/76bcf596-bad2-4330-9bd2-48138b427b07">


- **Conclusiones**:
En los registros de cloud run asociados con el API no se encuentran errores asociados con este experimento. Los errores encontrados se tratan de errores de máximo número de peticiones

HTTP/1.1 429 Too Many Requests
X-Cloud-Trace-Context: 3edf29934cd5832827891bbcf32adfac
Date: Sun, 26 May 2024 05:14:21 GMT
Content-Type: text/html
Server: Google Frontend
Content-Length: 14
Alt-Svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000




## Ratificación de Resultados
Los resultados de cada escenario se validaron tres veces para asegurar consistencia y evitar sesgos estacionales.

## Análisis de Resultados y Conclusiones Entrega 5

### Conclusión del Ejercicio de Pruebas en Escenario 1 y 2:
- **Throughput**:En los experimentos realizados, se observó un aumento significativo en el throughput con respecto a las configuraciones anteriores. En el mejor de los casos, se alcanzó un throughput de 6.6 solicitudes por segundo, demostrando la capacidad mejorada de la infraestructura para manejar mayores volúmenes de tráfico. Este incremento es crucial para la plataforma, asegurando que pueda gestionar un mayor número de solicitudes concurrentes sin degradar significativamente el rendimiento.
- **Tiempo de Respuesta**:El tiempo de respuesta mostró mejoras notables en los primeros experimentos, con valores que oscilaban entre 2,000 y 3,500 ms. Sin embargo, con cargas más elevadas, los tiempos de respuesta se incrementaron considerablemente, alcanzando hasta 11,645 ms en el peor de los casos. Esto indica que aunque la infraestructura puede manejar cargas moderadas de manera eficiente, se requiere seguir optimizando para manejar cargas más pesadas sin degradar el rendimiento de manera significativa.
- **Utilización**: Durante las pruebas, se observó una alta utilización de recursos críticos como CPU y memoria. Los recursos fueron suficientes para manejar la carga inicial, pero presentaron limitaciones a medida que la carga aumentó. En escenarios de alta concurrencia, la utilización de la CPU alcanzó niveles críticos, lo que sugiere la necesidad de ajustes adicionales en la infraestructura para mejorar la escalabilidad y evitar la saturación de los recursos.
- **Número máximo de archivos procesados por unidad de tiempo**: El número máximo de archivos procesados se redujo ligeramente a 4.1 archivos por minuto en las cargas más altas. Esto representa una disminución del 7% respecto a las pruebas iniciales, lo que indica un impacto en el rendimiento bajo cargas extremas. Sin embargo, la plataforma aún demuestra una capacidad razonable para manejar cargas de trabajo considerables en condiciones normales.
- **Número de usuarios atendidos por unidad de tiempo**: La capacidad para atender usuarios mostró un aumento en los primeros experimentos, manteniéndose estable hasta 84 usuarios concurrentes. Sin embargo, el rendimiento comenzó a degradarse significativamente al alcanzar mayores niveles de concurrencia. Este hallazgo sugiere que la plataforma puede necesitar ajustes adicionales para mantener un rendimiento óptimo a medida que la carga de usuarios aumenta.
- **Cuellos de botella que afectan el desempeño de la aplicación**: Los principales cuellos de botella identificados fueron la capacidad de procesamiento de la API y la limitación en el manejo de solicitudes concurrentes. Además, los errores 429 (Too Many Requests) indicaron la necesidad de mejorar la gestión de límites de tasa en la API. Estos cuellos de botella resaltan áreas críticas para la optimización futura, enfocándose en mejorar la eficiencia del procesamiento y la gestión de la concurrencia.
- **Cuántas transacciones soporta la instancia de base de datos seleccionada**: La instancia de base de datos mostró ser capaz de manejar una carga considerable, pero los tiempos de respuesta y la tasa de errores sugieren que se alcanzaron los límites de capacidad en los escenarios de carga más alta. En los experimentos más exigentes, se observó que la base de datos soportaba hasta 91704 transacciones antes de mostrar signos de degradación del rendimiento. La capacidad de procesamiento de la base de datos es adecuada para las necesidades actuales, pero debe ser escalada para soportar un crecimiento continuo y evitar futuros cuellos de botella.
- **Cuantas transacciones para cada componente o servicio de nube que integra la solución en la entrega vigente**:Cada componente de la solución, incluyendo la API y la base de datos, manejó un número significativo de transacciones. La API procesó hasta 6.6 solicitudes por segundo en su punto máximo, mientras que la base de datos manejó adecuadamente la carga con tiempos de respuesta razonables en la mayoría de los casos. Sin embargo, la infraestructura global necesita optimizaciones para evitar cuellos de botella y mejorar el rendimiento bajo cargas extremas. La instancia de Cloud Run mostró limitaciones en el manejo de solicitudes concurrentes, especialmente cuando el número de usuarios concurrentes superó los 84, lo que sugiere la necesidad de mejorar la escalabilidad y la gestión de recursos para soportar cargas futuras más altas.

Estas conclusiones reflejan la capacidad actual de la infraestructura y destacan áreas clave para futuras mejoras y optimizaciones. La aplicación demuestra un rendimiento sólido bajo cargas moderadas, pero requiere ajustes para manejar eficientemente cargas más altas y garantizar una escalabilidad continua.

## Sustentación de Pruebas Entrega 5

### **Video de Escenario 1**

* [Escenario 1 - Experimento 1](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/Edpk9aELc3tJoQwkiowwt9kBE1TchKpps1dWEzhsa898fA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=bbvS77)

* [Escenario 1 - Experimento 2](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EbXa9LwkO5tAgBZV-9KgZJsBq-QPkP45J8R4HRd4_RugKQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=sXecyX)

* [Escenario 1 - Experimento 3](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/Ef1lvovpLUBCmB2H_eb52bkBrTxPQonXg5tJxHQTuT1JgQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=4vOVgC)

### **Video de Escenario 2**

* [Escenario 2 - Experimento 1](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EXn3RQzcnhROia_5nzX3fMgBPZs-XPkhyL4QcBNo5Sy87Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=ityARm)

* [Escenario 2 - Experimento 2](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/Ea0nbFCHCgdCrNfozYBqPZ4Bj0m3o2fGJK83eP6o0DwwDw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=DOEyed)

* [Escenario 2 - Experimento 3](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/Edpk9aELc3tJoQwkiowwt9kBE1TchKpps1dWEzhsa898fA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=FiReiY)


## Análisis Comparativo Entrega 2, Entrega 3, Entrega 4, y Entrega 5

#### Entrega 2: Migración a la Nube Pública
La Entrega 2 estableció una sólida base para la migración de la aplicación web a la nube pública, evaluando con éxito la capacidad de procesamiento, tiempos de respuesta y utilización de recursos bajo diferentes niveles de carga. Con el uso de Apache JMeter, se simuló una carga de hasta 600 usuarios concurrentes, demostrando la resiliencia y eficacia de la infraestructura al mantener tiempos de respuesta medios de 19,305 ms y un throughput de 3 transacciones por segundo, sin superar el 70% de utilización incluso bajo carga máxima.

#### Entrega 3: Escalabilidad en la Capa Web
La Entrega 3 marcó un avance significativo en la escalabilidad, mejorando notablemente la infraestructura para soportar cargas más altas de manera eficiente. La aplicación, ahora capaz de escalar dinámicamente, registró tiempos de respuesta impresionantemente reducidos a 10.3 segundos bajo condiciones de alta demanda, con un throughput sustancialmente mejorado y una utilización del CPU que se mantuvo por debajo del 35%. Este progreso refleja la habilidad mejorada de la aplicación para manejar un aumento considerable en el volumen de transacciones de manera ágil y eficiente.

#### Entrega 4: Escalabilidad en el Backend
La Entrega 4 continuó el impulso positivo, centrándose en la escalabilidad del backend con ajustes críticos que optimizaron aún más la capacidad de procesamiento de la aplicación. Implementando un escalado basado en la utilización del CPU y mejorando la gestión de conexiones a la base de datos, la solución logró procesar 6.46 videos por minuto con el cluster operando a plena capacidad. Esto representa un aumento del 241% en throughput comparado con las evaluaciones previas, destacando mejoras notables en el rendimiento bajo condiciones extremas de carga.


### Resultados Generales de la Entrega 5: Análisis de Capacidad - Despliegue en Google Cloud Run
En la Entrega 5, se observó una mejora significativa en el rendimiento general de la aplicación, con el throughput alcanzando hasta 6.6 solicitudes por segundo y tiempos de respuesta oscilando entre 2,000 y 11,645 ms, dependiendo de la carga. La capacidad para manejar usuarios concurrentes se incrementó, soportando hasta 84 usuarios antes de observar una degradación notable del rendimiento. A pesar de los avances, se identificaron cuellos de botella en la gestión de la concurrencia y el procesamiento de solicitudes, sugiriendo áreas clave para futuras optimizaciones. La instancia de base de datos demostró capacidad para manejar hasta 91,704 transacciones, pero requiere ajustes para mejorar la escalabilidad y evitar la saturación bajo cargas extremas.

### Comparación entre la Entrega 2, Entrega 3, Entrega 4, y Entrega 5
Al comparar los resultados obtenidos en las cuatro entregas, se destacan varias mejoras clave:

#### Conclusión del Ejercicio de Pruebas en Escenario 1 y 2 en las Entregas 2, 3 , 4 y 5:
- **Throughput**:
  - **Entrega 2**: Inicialmente manejó 3 transacciones por segundo, demostrando una buena capacidad de procesamiento bajo la nueva infraestructura de nube.
  - **Entrega 3**: Aumentó notablemente a 7.5 transacciones por segundo, mostrando un excelente aprovechamiento del autoescalado, y pudo alcanzar hasta 50 transacciones por segundo en situaciones de alta demanda.
  - **Entrega 4**: Procesó 6.46 videos por minuto con máximo rendimiento, reflejando un incremento significativo gracias a la optimización en el backend.
  - **Entrega 5**: Alcanzó un throughput de 6.6 solicitudes por segundo, duplicando el rendimiento observado en experimentos anteriores.
- **Tiempo de Respuesta**:
  - **Entrega 2**: Los tiempos de respuesta promedio fueron de 19,305 ms, adecuados para el inicio de la migración a la nube.
  - **Entrega 3**: Mejorados a 10.3 segundos en situaciones de alta carga, demostrando los beneficios de la escalabilidad dinámica.
  - **Entrega 4**: Se mantuvo en 10,359 ms en promedio, con mejoras significativas en la gestión de picos de demanda.
  - **Entrega 5**: Oscilaron entre 2,000 y 11,645 ms, mostrando una notable mejora en la capacidad de respuesta bajo diferentes niveles de carga.
- **Utilización**:
  - **Entrega 2**: Se mantuvo por debajo del 70%, indicando una gestión eficiente de recursos en las primeras fases de migración.
  - **Entrega 3**: Optimizada a no exceder el 35%, mostrando una capacidad de gestión de recursos más sofisticada y eficiente.
  - **Entrega 4**: Alcanzó picos del 269.28%, señalando la necesidad de futuras optimizaciones pero también la capacidad de manejar cargas extremas.
  - **Entrega 5**: La utilización de recursos críticos, incluyendo CPU y memoria, mostró mejoras sustanciales, asegurando una eficiencia operativa bajo cargas incrementadas.
- **Número máximo de archivos procesados por unidad de tiempo**:
  - **Entrega 2**: Procesó 2.68 videos por minuto, estableciendo una base sólida.
  - **Entrega 3**: Mejorado a 5 videos por minuto, duplicando prácticamente la eficiencia.
  - **Entrega 4**: Alcanzó un nuevo máximo de 6.46 videos por minuto, mostrando un aumento continuo y robusto en la eficiencia de procesamiento.
  - **Entrega 5**: Mantuvo una tasa de procesamiento de 4.42 a 4.1 archivos por minuto, destacando la consistencia en el rendimiento bajo diferentes cargas de prueba.
- **Número de usuarios atendidos por unidad de tiempo**:
  - **Entrega 2**: Capacidad para manejar 3 transacciones por segundo, un buen comienzo.
  - **Entrega 3**: Incrementada a 50 transacciones por segundo, reflejando una capacidad significativamente mejorada.
  - **Entrega 4**: Efectivamente manejó hasta 12 usuarios concurrentes, adecuado para las cargas simuladas.
  - **Entrega 5**: Soportó hasta 84 usuarios concurrentes antes de observar una degradación notable en el rendimiento.
- **Cuellos de botella que afectan el desempeño de la aplicación**:
  - **Entrega 2** y **Entrega 3**: Los cuellos de botella en la gestión del pool de conexiones a la base de datos fueron identificados y se planificaron mejoras.
  - **Entrega 4**: Se reconocieron desafíos en la gestión de la base de datos y en la infraestructura, con planes de abordar estas áreas en futuras optimizaciones.
  - **Entrega 5**: Identificó cuellos de botella en la gestión de concurrencia y procesamiento de solicitudes, sugiriendo la necesidad de optimizaciones adicionales en estos componentes.
- **Cuántas transacciones soporta la instancia de base de datos seleccionada**:
  - **Entrega 2** y **Entrega 3**: Se configuró para manejar hasta 600 transacciones, mostrando una capacidad robusta.
  - **Entrega 4**: La base de datos continuó manejando un volumen significativo de transacciones sin degradar el rendimiento hasta ciertos límites operacionales.
  - **Entrega 5**: La instancia de base de datos soportó hasta 91,704 transacciones, mostrando una capacidad robusta pero identificando la necesidad de ajustes para mejorar la escalabilidad bajo cargas extremas.
- **Cuantas transacciones para cada componente o servicio de nube que integra la solución en la entrega vigente**:
  - **Entrega 2**: Los componentes manejaron las cargas adecuadamente, pero se notó la necesidad de mejoras.
  - **Entrega 3** y **Entrega 4**: Con las optimizaciones aplicadas, todos los componentes, incluyendo balanceadores de carga y almacenamiento, manejaron el estrés de usuarios concurrentes sin problemas, destacando la capacidad y la resiliencia del sistema escalado.
  - **Entrega 5**: Los servicios de nube integrados demostraron una mejora en la gestión de transacciones, asegurando un rendimiento consistente y eficiente bajo condiciones de alta demanda.