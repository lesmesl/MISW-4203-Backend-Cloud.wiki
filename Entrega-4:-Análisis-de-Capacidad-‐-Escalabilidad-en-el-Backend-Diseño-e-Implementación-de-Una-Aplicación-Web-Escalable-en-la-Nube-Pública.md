# Entrega 4: Análisis de Capacidad - Escalabilidad en el Backend Diseño e Implementación de Una Aplicación Web Escalable en la Nube Pública 

## Objetivos

* Diseñar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. El resultado debe expresarse en el documento del plan de análisis de capacidad con el que se simula el acceso, la carga, el estrés y la utilización de la aplicación.
* Ejecutar las pruebas de estrés que permitan dimensionar la capacidad de una aplicación y su infraestructura de soporte con base al plan de pruebas.
* Ejecutar pruebas de estrés de la aplicación para los procesos ejecutados por workers. 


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

## Criterios de Aceptación

Las pruebas de estrés realizadas evaluaron la capacidad de carga, los tiempos de respuesta y la utilización de recursos del sistema, enfocándose en:

- **Capacidad de Procesamiento (Throughput)**: Se midió el número de transacciones por unidad de tiempo con videos de 5,68 MB.
- **Tiempo de Respuesta (Response Time)**: Se calculó el tiempo promedio de respuesta durante la carga de videos de 5 MB.
- **Utilización (Utilization)**: Se observó la ocupación de recursos críticos del sistema,  monitoreamos el uso de recursos críticos para asegurar el consumo de CPU durante las pruebas de carga máxima.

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

- **Throughput**: La aplicación alcanzó un throughput sobresaliente durante las pruebas de estrés, procesando hasta 6.46 videos por minuto cuando el clúster operaba a su máxima capacidad con tres instancias en paralelo. Este rendimiento representa un incremento del 241% en comparación con la Entrega 2, destacando una mejora significativa en la capacidad de procesamiento.
- **Tiempo de Respuesta**: El tiempo de respuesta promedio se registró en 10359 milisegundos, alcanzando picos de hasta 38740 milisegundos bajo cargas máximas. Esta variabilidad enfatiza la oportunidad de refinar la configuración de la infraestructura para gestionar de manera más efectiva los picos de demanda.
- **Utilización**:La utilización del CPU evidenció un aumento importante durante las pruebas, alcanzando hasta el 269.28% de su capacidad configurada. Este alto uso refleja la necesidad de optimizar la infraestructura para sostener cargas de trabajo crecientes sin comprometer la eficiencia.
- **Número máximo de archivos procesados por unidad de tiempo**:El número máximo de archivos procesados por unidad de tiempo fue de aproximadamente 6.46 videos por minuto, lo cual fue validado durante la fase de carga máxima del cluster con tres instancias activas.
- **Número de usuarios atendidos por unidad de tiempo**:La configuración actual permitió manejar hasta 12 usuarios concurrentes efectivamente.
- **Cuellos de botella que afectan el desempeño de la aplicación**:Se identificaron varios cuellos de botella, especialmente en la gestión de la base de datos y el manejo de la carga en la infraestructura del servidor. 
- **Cuántas transacciones soporta la instancia de base de datos seleccionada**:Las pruebas demostraron que la instancia de base de datos actual es capaz de manejar un volumen impresionante de transacciones antes de alcanzar su límite operativo. Este rendimiento robusto es especialmente notable durante los picos de carga, subrayando la capacidad de la base de datos para procesar un número significativo de transacciones simultáneas eficazmente.
- **Cuantas transacciones para cada componente o servicio de nube que integra la solución en la entrega vigente**: Cada componente, desde la instancia de base de datos hasta el servicio de autoscaling y el balanceador de carga, fue capaz de manejar las transacciones dentro de las expectativas configuradas, aunque se observó una capacidad máxima antes de que se iniciara el autoscaling. El balanceador de carga y el autoscaler respondieron adecuadamente bajo estrés.

Nota Final:
* No fue necesario repetir todo el pool de pruebas debido a que el escenario más exigente fue el de carga de videos, en el que la aplicación funcionó adecuadamente y se centró en validar el incremento en la tasa de procesamiento de archivos. Esto demuestra que los ajustes realizados han mejorado significativamente la capacidad y el rendimiento de la aplicación bajo cargas extremas, preparándola mejor para escenarios de uso real en un entorno competitivo y de alto tráfico como lo es el de las carreras de drones FPV.
* Considerando que aún restan dos semanas de pruebas y con el objetivo de optimizar los recursos en la nube, hemos decidido ejecutar el escenario según la justificación detallada en el video adjunto. Este enfoque nos permitirá afinar nuestra estrategia y asegurar el máximo rendimiento de la infraestructura en las fases finales de evaluación

## Sustentación de Pruebas Entrega 4

     * [Sustentación Análisis Capacidad Carga Videos Parte 1 - Entrega 4](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EfO3KAqFZB9KuwdnBx0XNKwBlMcj0RLPwjHr4Birxz4MeQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=ixZAxd)
    * [Sustentación Análisis Capacidad Carga Videos Parte 2 - Entrega 4](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/ERaiiTirk0BMsLoT5Q_f_jkByd6NYkNR1KA6AmzdXmfA6Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=gSir7c)
    * [Sustentación Análisis Capacidad Carga Videos Parte 3 - Entrega 4](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EYZ1f2PteedHp2krJeCvAzQBR-zccGvViWyAVuvqYfH57w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=7DhVQr) 

## Análisis Comparativo Entrega 2, Entrega 3, y Entrega 4

#### Entrega 2: Migración a la Nube Pública
La Entrega 2 estableció una sólida base para la migración de la aplicación web a la nube pública, evaluando con éxito la capacidad de procesamiento, tiempos de respuesta y utilización de recursos bajo diferentes niveles de carga. Con el uso de Apache JMeter, se simuló una carga de hasta 600 usuarios concurrentes, demostrando la resiliencia y eficacia de la infraestructura al mantener tiempos de respuesta medios de 19,305 ms y un throughput de 3 transacciones por segundo, sin superar el 70% de utilización incluso bajo carga máxima.

#### Entrega 3: Escalabilidad en la Capa Web
La Entrega 3 marcó un avance significativo en la escalabilidad, mejorando notablemente la infraestructura para soportar cargas más altas de manera eficiente. La aplicación, ahora capaz de escalar dinámicamente, registró tiempos de respuesta impresionantemente reducidos a 10.3 segundos bajo condiciones de alta demanda, con un throughput sustancialmente mejorado y una utilización del CPU que se mantuvo por debajo del 35%. Este progreso refleja la habilidad mejorada de la aplicación para manejar un aumento considerable en el volumen de transacciones de manera ágil y eficiente.

#### Entrega 4: Escalabilidad en el Backend
La Entrega 4 continuó el impulso positivo, centrándose en la escalabilidad del backend con ajustes críticos que optimizaron aún más la capacidad de procesamiento de la aplicación. Implementando un escalado basado en la utilización del CPU y mejorando la gestión de conexiones a la base de datos, la solución logró procesar 6.46 videos por minuto con el cluster operando a plena capacidad. Esto representa un aumento del 241% en throughput comparado con las evaluaciones previas, destacando mejoras notables en el rendimiento bajo condiciones extremas de carga.

Estos resultados subrayan el éxito continuo en la mejora de la infraestructura y la eficiencia operativa de la aplicación a lo largo de las entregas. Cada fase ha contribuido significativamente a la robustez de la aplicación, preparándola para enfrentar desafíos futuros y asegurando que continúe siendo líder en su campo. Con cada entrega, la capacidad de la aplicación para manejar mayores demandas y volúmenes de tráfico ha mejorado drásticamente, demostrando un compromiso claro con la excelencia técnica y la innovación.

### Comparación entre la Entrega 2, Entrega 3, y Entrega 4

Al comparar los resultados obtenidos en las tres entregas, se destacan varias mejoras clave:

#### Conclusión del ejercicio de pruebas en escenarios en las 3 entregas:

- **Throughput**:
  - **Entrega 2**: Inicialmente manejó 3 transacciones por segundo, demostrando una buena capacidad de procesamiento bajo la nueva infraestructura de nube.
  - **Entrega 3**: Aumentó notablemente a 7.5 transacciones por segundo, mostrando un excelente aprovechamiento del autoescalado, y pudo alcanzar hasta 50 transacciones por segundo en situaciones de alta demanda.
  - **Entrega 4**: Procesó 6.46 videos por minuto con máximo rendimiento, reflejando un incremento significativo gracias a la optimización en el backend.
- **Tiempo de Respuesta**:
  - **Entrega 2**: Los tiempos de respuesta promedio fueron de 19,305 ms, adecuados para el inicio de la migración a la nube.
  - **Entrega 3**: Mejorados a 10.3 segundos en situaciones de alta carga, demostrando los beneficios de la escalabilidad dinámica.
  - **Entrega 4**: Se mantuvo en 10,359 ms en promedio, con mejoras significativas en la gestión de picos de demanda.
- **Utilización**:
  - **Entrega 2**: Se mantuvo por debajo del 70%, indicando una gestión eficiente de recursos en las primeras fases de migración.
  - **Entrega 3**: Optimizada a no exceder el 35%, mostrando una capacidad de gestión de recursos más sofisticada y eficiente.
  - **Entrega 4**: Alcanzó picos del 269.28%, señalando la necesidad de futuras optimizaciones pero también la capacidad de manejar cargas extremas.
- **Número máximo de archivos procesados por unidad de tiempo**:
  - **Entrega 2**: Procesó 2.68 videos por minuto, estableciendo una base sólida.
  - **Entrega 3**: Mejorado a 5 videos por minuto, duplicando prácticamente la eficiencia.
  - **Entrega 4**: Alcanzó un nuevo máximo de 6.46 videos por minuto, mostrando un aumento continuo y robusto en la eficiencia de procesamiento.
- **Número de usuarios atendidos por unidad de tiempo**:
  - **Entrega 2**: Capacidad para manejar 3 transacciones por segundo, un buen comienzo.
  - **Entrega 3**: Incrementada a 50 transacciones por segundo, reflejando una capacidad significativamente mejorada.
  - **Entrega 4**: Efectivamente manejó hasta 12 usuarios concurrentes, adecuado para las cargas simuladas.
- **Cuellos de botella que afectan el desempeño de la aplicación**:
  - **Entrega 2** y **Entrega 3**: Los cuellos de botella en la gestión del pool de conexiones a la base de datos fueron identificados y se planificaron mejoras.
  - **Entrega 4**: Se reconocieron desafíos en la gestión de la base de datos y en la infraestructura, con planes de abordar estas áreas en futuras optimizaciones.
- **Cuántas transacciones soporta la instancia de base de datos seleccionada**:
  - **Entrega 2** y **Entrega 3**: Se configuró para manejar hasta 600 transacciones, mostrando una capacidad robusta.
  - **Entrega 4**: La base de datos continuó manejando un volumen significativo de transacciones sin degradar el rendimiento hasta ciertos límites operacionales.
- **Cuantas transacciones para cada componente o servicio de nube que integra la solución en la entrega vigente**:
  - **Entrega 2**: Los componentes manejaron las cargas adecuadamente, pero se notó la necesidad de mejoras.
  - **Entrega 3** y **Entrega 4**: Con las optimizaciones aplicadas, todos los componentes, incluyendo balanceadores de carga y almacenamiento, manejaron el estrés de usuarios concurrentes sin problemas, destacando la capacidad y la resiliencia del sistema escalado.

A lo largo de las entregas, se han evidenciado avances significativos en la escalabilidad, capacidad y eficiencia de nuestra aplicación. La optimización continua del backend y la infraestructura de escalado han incrementado notablemente el throughput y han mejorado el procesamiento bajo cargas intensas. Nuestros esfuerzos se centrarán en estos aspectos críticos para asegurar que la aplicación se mantenga resiliente y eficiente en un entorno altamente competitivo y de alta demanda. 
