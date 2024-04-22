# Pruebas Iniciales de Validación Inicial de Análisis General de Resultados de los Experimentos de Estrés

## Contexto General
Los resultados y análisis de una serie de pruebas de estrés diseñadas para evaluar la capacidad de la infraestructura de la International FPV Drone Racing League (IDRL) en un entorno de nube pública. Las pruebas fueron orientadas a entender cómo la aplicación maneja diferentes cargas y qué mejoras se pueden implementar para optimizar el rendimiento y la escalabilidad.

## Metodología de las Pruebas
- **Herramienta Utilizada**: Apache JMeter, configurado para simular peticiones HTTP a nivel de usuario concurrente.
- **Escenarios de Prueba**: Desde operaciones básicas de carga y consulta de videos. 
- **Infraestructura de Pruebas**: Despliegue en contenedores en un entorno local con escalado en la nube simulado para pruebas de carga.
- **Configuraciones de JMeter**: Diversas configuraciones de usuarios concurrentes.

## Ejecución de Pruebas de Estrés sobre el Modelo Local

### Objetivo
Evaluar el rendimiento bajo cargas variadas en un ambiente controlado local sin influencia de la red externa.

### Resultados
- **Tiempos de Respuesta**: Incremento lineal observado, con tiempos máximos en el último experimento.
- **Throughput**: Mayor en baja concurrencia, disminuye con más usuarios.


## Carga de videos
Se centraron las pruebas en la carga y edición de videos con una relación de aspecto no estándar y duraciones mínimas, evaluando cómo afectan estas condiciones al rendimiento del sistema.

### Experimentos de Estabilización del sistema: 

* Experimento 1:
- Objetivo: Evaluar la consistencia del comportamiento del sistema.
- Resultado: No se logró estabilizar el comportamiento del sistema, indicando variabilidad en la respuesta bajo condiciones normales.

* Experimento 2:
- Observación Específica: Segundo pico notable a las 23:15.
- Resultado: Variabilidad en los tiempos de respuesta, sugiriendo posibles puntos de estrés bajo ciertas condiciones de carga.

* Experimento 3:
- Objetivo: Confirmar un comportamiento estable en tiempos de respuesta para ejecutar pruebas prolongadas.
- Resultado: Se observó un comportamiento estable, lo que llevó a la decisión de ejecutar una prueba infinita para validar la consistencia a largo plazo.

### Pruebas de Estrés Incrementadas

* Experimento 4:
- Modificación: Reducción del intervalo de ramp-up en un 25%, aumentando la frecuencia de interacciones de cada 6 segundos a 4,5 segundos.
- Resultados:Todas las tareas de creación fueron exitosas con respuestas HTTP 200.
Se observó una mayor varianza en el tiempo de respuesta, aunque el sistema permaneció predecible.

* Experimento 5:
- Modificación: Reducción adicional del ramp-up en un 50%, aumentando la frecuencia a cada 3 segundos.
- Resultados: Continuó la tendencia de respuestas exitosas y el sistema mantuvo un comportamiento predecible y estable.

* Experimento 6:
- Modificación: Incremento de la frecuencia de peticiones a cada 1,5 segundos.
- Resultados: Aunque todas las creaciones de tareas fueron exitosas, se notó un aumento en la varianza de los tiempos de respuesta, indicando un posible inicio de degradación del rendimiento.

* Experimento 7:
- Modificación: Frecuencia de peticiones cada 0,75 segundos.
Resultados: Se logró una alta tasa de éxito en la creación de tareas, pero solo se cargaron y procesaron 78 de 100 videos, destacando problemas significativos bajo extrema carga.
- Tipos de Errores Detectados: Errores relacionados con el procesamiento de videos, incluyendo problemas con FFmpeg y errores al acceder a archivos temporales, lo que sugiere limitaciones en el manejo de archivos bajo alta concurrencia.

* Experimento 8:
- Resultado: Se replicaron condiciones similares al Experimento 7 para confirmar la persistencia de fallos.
- Observación: Se cargaron y procesaron 79 videos, indicando una ligera mejora pero aún insuficiente para considerar el sistema completamente robusto.

* Experimento 9:
- Objetivo: Aumentar aún más la frecuencia de peticiones.
- Resultado: Solo 34 de los videos se cargaron y procesaron, con errores similares a experimentos anteriores, resaltando la necesidad urgente de optimización para soportar altas cargas.

## Consulta de Videos

### Consulta de Videos
Se evaluó la capacidad del sistema para manejar múltiples accesos simultáneos a videos, midiendo los tiempos de respuesta y la eficacia en la entrega de contenido.

## Ejecución de Pruebas de Estrés sobre el Modelo de Despliegue

### Objetivo
Evaluar la capacidad en un entorno que simula producción con carga de red real.

### Resultados
- **Capacidad de Escalado**: Adecuada hasta usuarios, luego degrada.
- **Recursos Utilizados**: Alta utilización de CPU durante picos.

# Análisis General de Resultados de los Experimentos de Estrés

En el desarrollo de las pruebas de estrés para la plataforma de la International FPV Drone Racing League (IDRL), se han llevado a cabo varios experimentos para evaluar la capacidad de la aplicación y su infraestructura de soportar diferentes niveles de carga. A continuación, se presenta un análisis detallado de los resultados obtenidos en cada experimento, destacando los tiempos de respuesta, tasas de éxito, latencia, bytes enviados y recibidos, y throughput.

## Estadísticas Clave y Observaciones

Los resultados muestran variaciones significativas en los tiempos de respuesta y throughput entre los diferentes experimentos, lo cual es indicativo de cómo la aplicación maneja cargas incrementales y qué componentes podrían estar limitando el rendimiento.

### Tiempos de Respuesta
- **Promedio de Tiempos de Respuesta**: Los tiempos varían desde un promedio bajo de 571.50 ms en el Experimento 2 hasta un promedio muy elevado de 8616.20 ms en el Experimento 9.

Los tiempos de respuesta aumentan con el nivel de concurrencia en todos los experimentos. En cargas más altas, especialmente en el experimento 9, donde se alcanzaron los niveles máximos de usuarios simultáneos, se observó un aumento significativo en los tiempos de respuesta, indicativo de un posible cuello de botella en el manejo de conexiones simultáneas.
- **Máximos y Mínimos**: El tiempo de respuesta máximo más alto se registró en el Experimento 9 con 17734 ms, indicando un caso extremo de degradación del rendimiento.
- Es esencial optimizar la gestión de conexiones y posiblemente aumentar los recursos del servidor para mejorar la escalabilidad y el rendimiento bajo cargas altas.

### Throughput
- **Throughput Máximo**: El Experimento 2 mostró el throughput más alto con 1.75 solicitudes por segundo.
- **Throughput Mínimo**: El Experimento 9, que también tuvo los tiempos de respuesta más elevados, mostró el throughput más bajo, con solo 0.116 solicitudes por segundo, sugiriendo un punto de saturación del sistema bajo condiciones de carga muy pesadas.
- Los tiempos de conexión variaron poco entre los experimentos, lo cual es un indicativo de una buena configuración inicial de red. Sin embargo, los tiempos de inactividad mostraron picos en situaciones de alta carga, lo que sugiere que el servidor podría estar alcanzando su capacidad máxima.

### Latencia
- **Latencia Media y Máxima**: La latencia sigue un patrón similar a los tiempos de respuesta, con el Experimento 9 mostrando las cifras más altas.
- Se encontró una correlación positiva ya que mayores cargas de datos tienden a aumentar el tiempo de procesamiento. El aumento en el número de hilos también mostró un impacto directo en el incremento de la latencia.
- Optimizar el tamaño de los paquetes de datos y mejorar la eficiencia en la gestión de hilos podría reducir la latencia, especialmente bajo condiciones de alta concurrencia.


## Cuellos de Botella y Componentes Críticos

A partir de los resultados obtenidos, se identificaron varios cuellos de botella potenciales:
- **Base de Datos**: La instancia de base de datos comenzó a ser un cuello de botella con más de 200 conexiones concurrentes, lo que sugiere la necesidad de optimización o escalado vertical/horizontal.
- **Servicios de Autenticación**: Retrasos significativos durante las operaciones de autenticación y registro debido a la carga en el sistema de gestión de sesiones.
- **Capacidad de Procesamiento del Servidor**: El incremento dramático en tiempos de respuesta y la caída en throughput en los experimentos con mayor carga sugieren limitaciones en la capacidad de procesamiento.
- **Gestión de la Concurrencia**: El aumento en la cantidad de hilos activos no siempre resultó en mejoras en el throughput, lo que indica que la gestión de la concurrencia podría estar afectando el rendimiento.
- **Recursos de Red y Memoria**: Dado que los bytes enviados y recibidos se mantuvieron constantes, es probable que los recursos de red y memoria no sean los principales limitantes, aunque deberían monitorizarse durante cargas más intensivas.


## Ratificación de Resultados
Los resultados se validaron en múltiples ejecuciones para asegurar consistencia y minimizar sesgos.

## Recomendaciones y Conclusión de la Etapa Inicial 

Para próximos experimentos se recomienda realizar  ajustes en la configuración del servidor y optimizar el manejo de la concurrencia para mejorar el rendimiento. Asimismo, es esencial incorporar una herramienta de monitoreo en tiempo real para observar el uso de CPU, memoria, y red durante los experimentos futuros, lo que permitirá hacer ajustes proactivos y prevenir la degradación del rendimiento bajo cargas altas.
