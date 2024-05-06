# Entrega 3: Análisis de Capacidad - Diseñó e Implementación de una Aplicación Web escalable en la nube publica - Escalabilidad en la capa Web 

## Objetivos
* Diseñar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. El resultado debe expresarse en el documento del plan de análisis de capacidad con el que se simula el acceso, la carga, el estrés y la utilización de la aplicación.
* Ejecutar las pruebas de estrés que permitan dimensionar la capacidad de una aplicación y su infraestructura de soporte con base al plan de pruebas.
* Documentar  los resultados obtenidos tras diseñar y ejecutar escenarios de prueba para medir la capacidad máxima que los componentes del sistema de la aplicación web de la International FPV Drone Racing League (IDRL) pueden soportar.

## Herramienta para Análisis de Capacidad

**Herramienta Utilizada: Apache JMeter**
Apache JMeter se empleó nuevamente para generar peticiones HTTP simulando la carga de hasta 600 usuarios concurrentes. Esta herramienta proporcionó una visión clara del rendimiento y la capacidad de la aplicación en condiciones de alta demanda y permitiendo un análisis comparativo detallado del rendimiento y la capacidad antes y después de las optimizaciones de escalabilidad. 

## Metodología de las Pruebas
Se utilizaron diversas [Configuraciones de JMeter](https://uniandes-my.sharepoint.com/:u:/g/personal/i_sinning_uniandes_edu_co/ERDaEjy1PPNJuyncFd8P0VgBHHd7WUsKvweJbnYV7PjZ_Q?e=oUrpUg) para simular Las pruebas se configuraron con cargas de 10 a 600 usuarios concurrentes, utilizando las mismas configuraciones que en la Entrega 2 para asegurar comparabilidad durante los análisis de resultados. 

## Entorno de Prueba
El entorno de prueba consistió en:
- **Infraestructura**: Ejecución de contenedores localmente, con pruebas realizadas en instancia de cómputo independiente en la nube. 
- **Hardware**: Utilización de un equipo con Apple M1 Pro y 16 GB en Memoria RAM. Adicionalmente, se utilizó una instancia en la nube.
- **Red**: Conexión de alta velocidad utilizada para simular accesos concurrentes.
- **Pruebas con Videos de Tamaño Promedio**: Se evaluó la capacidad de procesamiento y el tiempo de respuesta con cargas de videos entre 5MB, y las optimizaciones realizadas posterior a la escalibilidad. 
- **Restricciones del Escenario**: El archivo de video a editar durante las pruebas debe contar con una relación de aspecto distinta  a 16:9 y una duración que sea superior a los 20 segundos que admite la plataforma.

## Criterios de Aceptación
Las pruebas de estrés realizadas evaluaron la capacidad de carga, los tiempos de respuesta y la utilización de recursos del sistema, enfocándose en:

- **Capacidad de Procesamiento (Throughput)**: Se midió la cantidad de transacciones que el sistema puede procesar por unidad de tiempo con videos de 5,68MB. 
- **Tiempo de Respuesta (Response Time)**: Se determinó el tiempo promedio que tarda el sistema en responder durante la carga de videos de 5MB.
- **Utilización (Utilization)**: Se observó la ocupación de recursos críticos del sistema, asegurando que el consumo máximo de la CPU no excediera el 70% durante las pruebas de carga pico.


# Escenarios de Pruebas y Ejecución de pruebas de Estrés


### Escenario 1: Carga de videos

[Archivo JMX para JMeter](https://uniandes-my.sharepoint.com/:u:/g/personal/i_sinning_uniandes_edu_co/ERDaEjy1PPNJuyncFd8P0VgBHHd7WUsKvweJbnYV7PjZ_Q?e=oUrpUg)

#### Experimento 1
- **Configuración de Concurrencia:** 
<img width="269" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/cb3e0bd1-e3e6-4ec0-b9d4-81256e96631c">

- **Throughput:** 2.4 transacciones por segundo
- **Tiempo de Respuesta:** 
<img width="791" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/bc6b7318-8eb0-4309-8f65-bff62f91e5e3">

- **Ilustración de resultados:**
<img width="1051" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/675025e2-8bde-4227-98e5-c49970af9094">

- **Monitoreo Desployment**
<img width="791" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/2e350632-f528-4058-af9b-f3144f113e64">


- **Conclusiones:** 
Sin haber realizado las refactorizaciones asociadas con el grupo de autoescalamiento encontramos: 

"En este caso el equipo encontró que los tiempos de respuesta del API fueron muy amplios en comparación con local, para este escenario con un promedio de respuesta cercano a los 19 segundos y un throughput de 31,6 transacciones por minuto. Con relación al uso de recursos el 95% de las veces el porcesador de la máquina tuvo una carga del 58%. Recordemos que en el escenario local docker indicaba un consumo del 600% - 700% haciendo alusión al uso de todos los núcleos disponibles por el procesador Apple M1."

En este caso los tiempos se redujeron significativamente pasando de un promedio de respuesta de 18,6 segundos a  4 segundos.  Así mismo, la gráfica de tiempo de respuesta denota estabilidad y predecibilidad de los tiempos de respuesta.  Cabe resaltar que respecto al deployment se puede observar en el monitoreo que el grupo de autoescalamiento subió hasta 3 instancias y ninguna superó el 50% del uso de CPU. Esta

#### Experimento 2
- **Configuración de Concurrencia:** 
<img width="277" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/fadd4300-eded-4255-aaca-27decac175c7">

- **Tiempo de Respuesta:**
<img width="786" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/860eb8fe-bb94-4cbf-a496-5b0e2ab59867">


- **Ilustración de resultados:**
<img width="804" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/be7421e2-6fa5-46bb-8bbc-02e8c1fdd65d">


- **Conclusiones:**
En el ejercicio anterior el tiempo de respuesta promedio fué de 39799 ms, esta vez encontramos nuevamente una reducción significativa en los mismos pasando a 6488 ms. Así mismo el throughput en el ejercicio anterior fué de 28,6 por minuto, con el nuevo despliegue es de 3 por segundo algo así como 180 por minuto.  Con relación al escalamiento concluimos que la configuración realizada tiene un defecto ya que sin que se cumpla el 70% de uso de CPU del cluster se están instanciando VMs, es así que se relanzó el experimento y encontramos un ajuste por ejecutar 

<img width="942" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/378a5d54-19d7-421d-84b8-68c96e174fcb">


En adelante se utilizará la nueva configuración del grupo de escalado. 

#### Experimento 3

El experimento 3 de la entrega 2 implicó reducir la concurrencia ya que se empezaron a evidenciar errores, es así q hemos determinado NO aplicar el experimento con referencia en la entrega anterior, en su lugar vamos a incrementar la concurrencia aprovechando las bondades del nuevo despliegue. En este caso vamos a multiplicar por 3 la carga entendiendo que una sola instancia soportó el anterior experimento y no conllevó el escalado horizontal de la infra del API por lo que se espera que fácilmente se pueda soportar una carga 3 veces mayor.  Al ejecutar pruebas preliminares se encontró que con 70% de uso de memoria se presentaban errores en el acceso a la base de datos:

idrl-api | ERROR:__main__:Error al decodificar el token: QueuePool limit of size 5 overflow 10 reached, connection timed out, timeout 30.00 (Background on this error at: https://sqlalche.me/e/20/3o7r)
idrl-api | INFO:werkzeug:130.211.2.172 - - [04/May/2024 23:48:02] "POST /api/tasks HTTP/1.1" 500 -

<img width="794" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/2058d35d-c0a8-4e70-9ff6-bf688520bbbf">

Cabe mencionar que el cluster NO instanció otra VM por lo que se determinó modificar el umbral de uso de CPU promedio que dispara la instanciación con el fin de revisar el comportamiento de la solución así:

<img width="454" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/7a60b86d-5d7d-4e5e-9f26-6e9610b82c36">

Se puede apreciar la instanciación de una nueva VM dado que se cumplió con el umbral de uso de memoria

<img width="1014" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/82b9eed2-85d8-4503-808d-02e391a7142a">

<img width="1098" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/d02addd8-36c9-46ed-9298-66d13e74ce64">

<img width="1012" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/99ab9382-34ec-488c-89c0-b2332412da8e">



- **Configuración de Concurrencia:**

<img width="293" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/3eccf4b3-ee78-4b55-9a0e-375d107551da">

- **Tiempo de Respuesta:** 
<img width="863" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/f1980b17-738e-4756-a079-ad5478b06502">

- **Ilustración de resultados:**
<img width="788" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/a7673834-1f21-4523-bec3-35a03e66d034">

- **Conclusiones:** 
Es importante tener en cuenta que en la entrega 2 máxima se soportaron 1,5 transacciones por segundo con tiempos de respuesta promedio de 27290 ms, en este caso estamos hablando de 4 veces esa carga  con tiempos de respuesta promedio de 19305ms.  Como se mencionó inicialmente fué necesario modificar la configuración del grupo de instancias a fin de escalar el despliegue del API lo cuál conllevó a tener múltiples instancia de la misma aplicación con pools de conexión a la base de datos independientes. Sobre este punto, estos recursos (pooles de conexión a la base de datos) independientes permitieron a la aplicación contar hasta con 3 veces más conexiones hacia la base de datos por lo cuál únicamente hubo un error en todas las pruebas realizadas. Este hallazgo también nos lleva a pensar que las pruebas de carga permiten dimensionar la carga que puede soporta una instancia y determinarse por instancias más ajustadas en el uso de recursos ( en este caso los pooles de conexión) que conllevarán ahorros en costos en la nube. 


#### Experimento 4

Dado que en el experimento anterior el sistema se comportó correctamente desde el punto de vista del API, pasamos a incrementar la carga al doble para encontrar un punto de quiebre del sistema bajo el deployment y configuración planteados.  En primer lugar esperamos a que el grupo de instancias desescalara las dos instancias adicionales y reestableciera el umbral de uso de CPU para el cluster:

<img width="1012" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/04bf5416-e1b1-499b-9be7-eaa71a1e4732">

Se pudo evidenciar que sobre cerca de 100 transacciones el cluster determinó la necesidad de instanciar otro nodo. Cuando se alcanzaron, del orden de, 300 peticiones el cluster inició la instanciación de una tercera instancia. 



- **Configuración de Concurrencia:** 
<img width="263" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/70e8312f-f432-4e88-a538-eae37f6cea1c">

- **Tiempo de Respuesta:** 
<img width="996" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/92171a82-7073-4203-9b33-5850a19c1da4">


- **Ilustración de resultados:**
<img width="999" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/85faf194-d94d-4c67-a8a8-8fcd8a4b5b4d">


- **Conclusiones:** 
Nuevamente ubicamos el error 
`{`
  `"data": null,`
  `"error": "QueuePool limit of size 5 overflow 10 reached, connection timed out, timeout 30.00 (Background on this error at: https://sqlalche.me/e/20/3o7r)",`
  `"message": "algo fall\u00f3"`
`}`

El cuál era esperable con el nivel de carga planteado, éste hallazgos permite concluir que es necesario:
- Afinar el pool de conexiones de cada instancia de la aplicación.
- Determinar cuál será el nivel máximo de carga soportado por la solución e impedir las solicitudes abriendo un circuito o controlando el flujo de atención configurando en el borde algún mecanismo de throttling.

Adicionalmente, el sistema se comportó de forma adecuada con tiempos de respuesta del orden de los 15 segundos. Comparado con la entrega 2 en donde para una carga de 1,5 transacciones por segundo teníamos tiempos promedio de 27290 ms, con un incremento en la carga 8 veces el tiempo promedio de respuesta fué casi la mitad. Queda cláramente demostrado que los ajustes en el deployment asociados con la escalabilidad en la capa del API beneficia significativamente las métricas de tiempo de respuesta y thoughput. 

El número de archivos procesados por minuto en la nube con modificaciones a la VM utilizada para el worker es de 2,5 archivos por minuto, 5 veces más que en la entrega 2. La diferencia radica en el tipo de máquina y almacenamiento que utilizamos en este despliegue. En la entrega anterior el worker se ejecutó en una máquina de tipo micro y con almacenamiento en una VM llamada FileServer, en este caso utilziamos un worker de tipo small y el almacenamiento se realizó en el servicio administrado de objetos de GCP. 


### Escenario 2: Consulta de Videos

* [Archivo JMX para JMeter](https://uniandes-my.sharepoint.com/:u:/g/personal/i_sinning_uniandes_edu_co/EZ2kWETHYHxIhrwweDltgeABjyEt1dzDhBzkdG0q0GQ8iQ?e=5BX7pk)

En la entrega anterior los 3 escenarios estaban basados en 100 consultas por segundo, 1 consulta por segundo y 2,5 consultas por segundo con 3850 registros en la base de datos.  En estas pruebas:

- Tenemos 8574 registros. 
- Se iniciará con la prueba de 100 consultas por segundo tal cuál como se inició en la entrega anterior
- Se inician las pruebas con el cluster con una única instancia y el mismo umbral de escalamiento del 35% de la CPU

<img width="1083" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/24d127e7-9e27-4927-99c1-09c05be3e286">



#### Experimento 1
- **Configuración de Concurrencia:** 
<img width="244" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/0ad34d2f-0cd5-4007-831c-24fb283de7c0">


- **Tiempo de Respuesta:**
<img width="798" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/fcb9f7af-8c78-4ded-aaa3-2ac0e318f955">


- **Ilustración de resultados:**
<img width="818" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/5670dce3-37db-42fd-9aca-5531ad4726e6">



- **Conclusiones:** 
a. El cuello de botella radica en el pool de conexiones hacia la base de datos. 
b. Cuando se tiene un único nodo en el cluster alcanza a responder correctamente durante cerca de 20 segundos, posteriormente todas las peticiones generan error por acceso a la base de datos.  
c. El cluster inicia el proceso de instanciación de los nodos adicionales lo cuál permite que la solución en conjunto vuelva a tener conexiones a la base de datos adicionales por lo que empieza a responder de forma correcta nuevamente. 
d. De las cerca de 20 mil peticiones el sistema únicamente logró atender 270. 
f. En general todas los nodos empiezan a tener problemas de acceso a la base de datos y todo confluye a que la solución en conjunto NO puede atender la demanda. Nota: A pesar de tener la configuración de máximo 3 nodos, el cluster escaló hasta 5 nodos.

<img width="1017" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/64655e01-4cdb-41be-a51e-dfc34543e7de">

g. El health checker reportó 2 errores en el cluster lo cuál indica que los nodos tuvieron un problema en atender la demanda por el puerto 80. 
<img width="271" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/71263d0c-414a-4b02-98a6-2a7f3e9a6a6a">


#### Experimento 2
- **Configuración de Concurrencia:** Se determina iniciar el proceso con los 2 nodos arriba y la misma configuración de concurrencia
- **Tiempo de Respuesta:** 
<img width="576" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/6139d9cf-6dc0-400e-ad9d-d4f1131eaa0a">


- **Ilustración de resultados:**
<img width="813" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/27b6a1b1-7481-41f0-8916-181a4e121f1e">

- **Conclusiones:** 
a. La configuración inicial del tamaño del cluster está correlacionada con el throughput de la aplicación. Si necesitamos cargas altas inesperadas, determinamos un máximo de txns por segundo y afinamos el pool de conexiones => un cluster que tenga un tamaño inicial de nodos superior a 1 permite que NO saturemos una única fuente de recursos de conexiones hacia sistemas como bases de datos o colas de mensajería por mencionar los que aplican para este ejercicio. 

#### Experimento 3
- **Configuración de Concurrencia:** Se determina iniciar el proceso con los 3 nodos arriba y una configuración de concurrencia de 50 txns por segundo. 
- **Tiempo de Respuesta:** 
<img width="771" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/464cb054-7f97-4c4e-9d61-23a4d76665ad">



- **Ilustración de resultados:**
<img width="760" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/f895f762-0163-4799-81a9-dc8feb48557e">


- **Conclusiones:** 
a. Se ratifica que con una configuración de 3 nodos (por enede 3 pooles de conexión hacia la base de datos) diferentes y el balanceo de la carga entre ellos, el sistema puede soportar 50 txns por segundo. 

## Ratificación de Resultados
Los resultados de cada escenario se validaron tres veces para asegurar consistencia y evitar sesgos estacionales.


## Análisis de Resultados y Conclusiones Entrega 3

* **Conclusión del ejercicio de pruebas en escenario 1 y 2:** 

- **Throughput**:
  Se observaron incrementos significativos en el throughput al escalar horizontalmente las instancias de la aplicación. En los experimentos, el throughput mejoró notablemente de 2.5 transacciones por segundo en configuraciones iniciales a 7.5 transacciones por segundo con la activación de tres nodos. Esta mejora subraya la capacidad del sistema para manejar un volumen de transacciones más alto bajo una infraestructura escalada adecuadamente.

- **Tiempo de respuesta**:
  El tiempo de respuesta medio experimentó una mejora considerable con la escalabilidad aplicada. Con una configuración de tres nodos bajo una carga de hasta 50 transacciones por segundo, el tiempo de respuesta se mantuvo estable alrededor de 10.3 segundos. Esto representa una mejora en comparación con experimentos iniciales donde los tiempos de respuesta eran más elevados, reflejando los beneficios de una gestión eficaz de la carga y la concurrencia.

- **Utilización**:
  La utilización del CPU se mantuvo optimizada a lo largo de los diferentes experimentos, con un uso que nunca excedió el 35% de la capacidad total incluso bajo las cargas más intensas. Este control efectivo de la utilización del CPU es indicativo de una buena configuración de autoescalado y de una infraestructura que puede manejar aumentos de carga sin llegar a la saturación.

- **Número máximo de archivos procesados por unidad de tiempo**:
  La implementación mejorada permitió procesar hasta 2.5 archivos por minuto, lo cual es un testimonio del aumento en la eficiencia operacional comparado con pruebas previas, donde la capacidad de procesamiento era significativamente menor.

- **Número de usuarios atendidos por unidad de tiempo**:
  El sistema pudo soportar hasta 120 usuarios concurrentes sin degradación notable en la performance, lo cual demuestra la robustez de la solución implementada y la eficacia de las estrategias de balanceo de carga y gestión de recursos.

- **Cuellos de botella que afectan el desempeño de la aplicación**:
  Los cuellos de botella más significativos se identificaron en la gestión de las conexiones a la base de datos. Se observaron errores y tiempos de espera elevados cuando se excedía la capacidad configurada del pool de conexiones, lo que sugiere que este es un área crítica para futuras optimizaciones.

- **Cuántas transacciones soporta la instancia de base de datos seleccionada**:
  La instancia de base de datos configurada con un pool ampliado demostró ser capaz de manejar hasta 50 transacciones por segundo de manera consistente sin signos de estrés o degradación del rendimiento, validando la eficacia de las mejoras realizadas en la configuración de la base de datos.

- **Cuantas transacciones para cada componente o servicio de nube que integra la solución en la entrega vigente**:
  Los componentes individuales, incluyendo el balanceador de carga, servicios de almacenamiento, y las instancias de computación, manejaron adecuadamente el estrés de hasta 120 usuarios concurrentes. La capacidad de procesar transacciones se mantuvo sin interrupciones significativas, excepto en situaciones donde se superaron los límites de conexión configurados, subrayando la importancia de una configuración adecuada del pool de conexiones y la infraestructura de red.

Esta entrega destacó mejoras notables en escalabilidad, capacidad de respuesta y gestión de recursos. El ajuste en la configuración del pool de conexiones y la optimización en el despliegue y la escalabilidad de las instancias resultaron en un sistema más robusto y capaz de manejar demandas más altas con eficiencia mejorada. Identificamos que la gestión de conexiones a la base de datos bajo cargas extremas sigue siendo una área crítica para optimización futura. Estos resultados establecen una base sólida para futuros aumentos en la capacidad y la resiliencia del sistema.

## Sustentación de Pruebas Entrega 3
* [**Video de Escenario 1**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EaPesB9r-btIoGh5TINIyEYBYoqD-uOyKetB8HUU_7dlxg?e=PS1b3N) 
* [**Video de Escenario 2**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EUR_6MJ2JI5MhUG23Rj8eOwBBxr4yB5-V2VzB-npi3vx2w?e=gk70sn)


## Análisis Comparativo Entrega 2 y Entrega 3 

#### Comparación entre la Entrega 2 y la Entrega 3

##### Entrega 2: Análisis de Capacidad - Migración de una Aplicación Web a la Nube Pública

La Entrega 2 se centró en la migración de una aplicación web a la nube pública, evaluando principalmente la capacidad de procesamiento, tiempos de respuesta y utilización de recursos bajo diferentes niveles de carga. Utilizando Apache JMeter, se simularon cargas de hasta 600 usuarios concurrentes. La infraestructura consistía en contenedores ejecutados localmente y en la nube, utilizando un equipo Apple M1 Pro. Las pruebas mostraron tiempos de respuesta medios de 19,305 ms y un throughput de 3 transacciones por segundo para la creación de tareas, con una utilización que no excedió el 70% en condiciones de carga máxima.

##### Entrega 3: Análisis de Capacidad - Diseño e Implementación de una Aplicación Web Escalable en la Nube

La Entrega 3 avanzó en la implementación de escalabilidad en la capa web, mejorando significativamente la infraestructura para soportar cargas más altas eficientemente. También con JMeter, se mantuvieron configuraciones similares pero con la aplicación ahora capaz de escalar dinámicamente. Los resultados fueron sobresalientes con tiempos de respuesta estabilizados a 10.3 segundos bajo cargas de hasta 50 transacciones por segundo, throughput mejorado y una utilización del CPU que nunca excedió el 35%. Esto refleja una mejora notable en la gestión de la escalabilidad y el rendimiento bajo cargas elevadas.


Al comparar los resultados obtenidos en ambas entregas, se destacan varias mejoras clave:
- **Throughput**:
  - **Entrega 2**: Creación de tareas: 3 transacciones por segundo.
  - **Entrega 3**: Aumentó a 7.5 transacciones por segundo con tres nodos activos. Mejorado significativamente con la capacidad de manejar hasta 50 transacciones por segundo gracias al escalado dinámico.

- **Tiempo de respuesta**:
  - **Entrega 2**: Creación de tareas: 19305 ms.
  - **Entrega 3**: Reducido a 10.3 segundos (10300 ms) en condiciones de alta carga, demostrando la eficiencia del escalado y optimización.

- **Utilización**:
  - **Entrega 2**: Mantenida por debajo del 70% en condiciones de carga máxima.
  - **Entrega 3**: Optimizada aún más con una utilización que no excedió el 35% incluso bajo cargas intensas.

- **Número máximo de archivos procesados por unidad de tiempo**:
  - **Entrega 2**: 2.68 por minuto.
  - **Entrega 3**: 5 archivos por minuto. Incrementado, reflejando una mejor capacidad de procesamiento debido a la infraestructura mejorada.

- **Número de usuarios atendidos por unidad de tiempo**:
  - **Entrega 2**: Creación de tareas: 3/segundo. 
  - **Entrega 3**: 50/Segundos. Capacidad incrementada para soportar hasta 50 transacciones por segundo.

- **Cuellos de botella que afectan el desempeño de la aplicación**:
  - **Entrega 2 y 3**: Pooles de conexión hacia la base de datos continúan siendo un área crítica para futuras optimizaciones.

- **Cuántas transacciones soporta la instancia de base de datos seleccionada**:
  - **Entrega 2 y 3**: 600. 
<img width="253" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/cc0f8188-cb45-4a4c-bf43-7e90da7c6ff5">

- **Cuantas transacciones para cada componente o servicio de nube que integra la solución en la entrega vigente**:
  - **Entrega 2**: Los componentes manejaron las cargas de prueba sin interrupciones mayores, pero con márgenes más estrechos en la capacidad de respuesta y utilización, evidenciando la necesidad de optimización y escalado que se abordó en la Entrega 3.
  - **Entrega 3**: Todos los componentes, incluidos los servicios de nube como balanceadores de carga, instancias de cómputo y almacenamiento, manejaron adecuadamente el estrés de los usuarios concurrentes.

Por lo tanto, concluimos que la capacidad de manejo de transacciones mejoró drásticamente, evidenciando la eficacia del escalado horizontal. Las optimizaciones y la mejor gestión de carga redujeron significativamente los tiempos de respuesta. Además, hemos optimizado aún más la eficiencia en el uso de los recursos en la Entrega 3. La capacidad de procesamiento de archivos se duplicó, reflejando una mejora sustancial. El notable incremento en la capacidad para manejar usuarios concurrentes demuestra la robustez de la solución escalada. Estos avances destacan el éxito en la implementación de una infraestructura de nube escalable y eficiente.


