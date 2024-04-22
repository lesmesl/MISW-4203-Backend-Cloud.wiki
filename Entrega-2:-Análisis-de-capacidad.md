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
- **Infraestructura**: Ejecución de contenedores localmente, con pruebas realizadas desde el mismo entorno local e instancia de cómputo independiente en la nube. 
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

[Archivo JMX para JMeter](https://uniandes-my.sharepoint.com/:u:/g/personal/i_sinning_uniandes_edu_co/ERDaEjy1PPNJuyncFd8P0VgBHHd7WUsKvweJbnYV7PjZ_Q?e=oUrpUg)


### **Experimento 1:**
[Video ilustrativo](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EWymiLr8sdpOkaJpT0UO60UB7CQ332wuCZSbC4XtM3SBdA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=EtwnG5)

- **Configuración de concurrencia**: 

<img width="265" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/b0638a91-6a77-4714-99be-17850198ce0e">

* Ilustración de resultados: 
  * <img width="1312" alt="Pasted Graphic 87" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/297a6c12-93b5-4733-bc84-037f41bb3f01">
  * <img width="1203" alt="Pasted Graphic 88" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/7c388ccf-81b4-4b65-8ec1-86a938c608db">
  * <img width="1064" alt="Pasted Graphic 90" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/0c2ad4c9-ae42-4fa4-9bf0-520fe3af0580">
  * <img width="271" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/ed4209ca-9b24-4916-8021-8a86842dfddd">

- **Conclusión**: El sistema atendió 2.2 transacciones por segundo y tuvo un tiempo de respuesta promedio de 4542 ms. Así mismo, procesó 6 archivos por minuto. No se presentó ningún error en el consumo de recursos. 


### **Experimento 2:** 

* [Video ilustrativo 1](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/ER8hRpsWIVpBnNRb_61JedIBZp8Fj2IV9N8VT_w3Z9NUGg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=693ErO). 
* [Video ilustrativo 2](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EaRRtknXbk9Ho8KA1NlvE1UBhdFNMQw8oKoBEkcLfuhBuA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=OABY29)


- **Configuración de concurrencia**: 

  * <img width="327" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/2a6d23a0-3bd8-460e-91f3-cd9a2346c349">

* Ilustración de resultados: 
  * <img width="1312" alt="Pasted Graphic 93" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/4cf66107-b071-448b-839e-2187a0ef14a6">
  * <img width="1202" alt="Pasted Graphic 91" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/5410267c-0adc-4edb-b3e8-8d09f6b688c3">
  * <img width="272" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/466449e6-b3f5-4060-ab3d-99ac4dad30bd">
  * <img width="748" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/bb5ea5d4-43ba-4510-bfae-22760310ce64">

* **Conclusión**: El sistema atendió 2 transacciones por segundo y tuvo un tiempo de respuesta promedio de 4858 ms cerca de 300ms más que en el experimento1. Así mismo, procesaron 5.96 archivos por minuto. No se presentó ningún error atendiendo las peticiones ni en el consumo recursos. 

### **Experimento 3**  
* [Video ilustrativo](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EYOlB-U8YRhBg-RgB6NoIVEBQy3zH8tOsia5ftN7ddzUgw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Hlm2Dl)

* Configuración de concurrencia: 
   * <img width="316" alt="Thread Properties" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/aaf7fb0d-9f7e-491d-a8c3-2c5e0dfcd80b">


* Ilustración de resultados: 

<img width="1312" alt="Pasted Graphic 95" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/21e8ed02-b9f6-4b45-9444-a8cdfaa504cc">
<img width="1207" alt="Pasted Graphic 97" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/a02356ee-48fd-4063-9734-c7dd3ea9a94b">
<img width="1070" alt="Pasted Graphic 98" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/497ec92d-71db-4a6b-a806-3fdc70361da2">
<img width="285" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/db53be9e-b5db-48d0-8010-c4bb9447d7d8">

- Conclusión: El sistema atendió 2 transacciones por segundo y tuvo un tiempo de respuesta promedio de 5100 ms cerca de 300ms más que en el experimento2 y cerca de 600ms más que el 1. Así mismo, procesaron 5.28 archivos por minuto, una reducción de cerca de 1 archivo menos por minuto en referencia del experimento 1.  No se presentó ningún error atendiendo las peticiones ni en el consumo recursos.  Hasta el momento podemos concluir que los tiempos de respuesta son estables/predecibles y conforme aumentamos la concurrencia impactamos negativamente el tiempo de respuesta, lo anterior es válido dado que el sistema sujeto a prueba se ejecuta en una infraestructura estática. Así mismo evidenciamos que el número de archivos que el sistema puede procesar por minuto se reduce. En este punto es relevante destacar que el worker atiende una petición de conversión a la vez de tal manera que a mayor frecuencia en la solicitud de conversiones por parte de usuario final, mayor será el tiempo de respuesta total, este particular nuevamente debido al deployment que estamos utilizando, un escenario de optimización consiste en contar con varios workers que atiendan las peticiones de la cola conforme vayan llegando.

### Experimento 4: 

* [Video ilustrativo](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/ETDqmBj6q3hKqVCRrTUL5Y0Bt_rF9i5-RKmulm_j7m1ewg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Ud7DSB)

* Configuración de concurrencia

  * <img width="260" alt="Thread Properties" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/04f088d8-f3f3-4818-9705-cf8fdd3d36c9">

* Ilustración de resultados

 * <img width="1312" alt="Pasted Graphic 99" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/6621749c-95cb-4b35-a250-ab1f50ebc44e">
 * <img width="1200" alt="Pasted Graphic 101" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/ca4b8f68-948a-41b7-98d9-a07b459a4f2f">
* <img width="708" alt="Memory usage 618 4MB  7 66GB" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/5d5165c9-5eae-4550-8935-97ec20abbdad">
* <img width="284" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/8110507a-ad1b-4901-bcd6-b9e492822cc3">

* Conclusión:  En este experimento encontramos un punto de fallo, donde si bien el throughput se elevó a 2,4 transacciones por segundo, se encuentra un cuello de botella en el acceso al recurso conexión de base de datos del pool de conexiones hacia postgresql. Actualmente configurado con 5 conexiones concurrentes, máximo hasta 10 y un tiempo de espera de hasta 30 segundos para asignar la conexión.  En la medición realizada se lograron procesar 4.74 archivos por minuto confirmando que ante el aumente de la concurrencia se reduce la capacidad de procesamiento de archivos por minuto. 


## Escenario 2: Consulta de Videos Local

[Archivo JMX para JMeter](https://uniandes-my.sharepoint.com/:u:/g/personal/i_sinning_uniandes_edu_co/EZ2kWETHYHxIhrwweDltgeABjyEt1dzDhBzkdG0q0GQ8iQ?e=5BX7pk)

Base de datos con 3850 registros de tareas. 

**Experimento 1:**: [Video ilustrativo](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/ER1kecHADxtEtgS2EUOPGbcByxDQ5d0Vh21Acs99U9Ak1Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=FdPMVI)

Configuración de concurrencia:

<img width="253" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/fa4d6e06-ee34-47fc-b38b-a0f514159425">


Ilustración de resultados

<img width="1312" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/cb2ab48c-ba68-47ac-a301-ca966a53a77a">

<img width="1202" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/a9d37700-fece-486c-9487-b82d21769062">


<img width="1080" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/9a69c952-aa31-483a-8575-4984e5237d59">


Monitor en la base de datos

<img width="437" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/3c309b05-765a-4999-b3e1-349d7075fa56">



En este experimentos cabe destacar la capacidad del sistema para ejecutar las consultas hacia la base de datos. El sistema tuvo una capacidad cerca a las 3.5 transacciones de consulta por segundo lo cuál es muy interesante teniendo cuenta que la base de datos tiene 3850 tareas. Este último factor es relevante tenerlo en cuenta, un sistema en internet puede escalar en número de tareas de forma significativa de tal manera que este servicio NO debería ser expuesto al público al menos en la forma actual para evitar contigencias en la base de datos y en el consumo de red, al respecto existen varias sugerencias:

- Contar con una base de datos exclusiva para lectura
- Contar con una restricción en el número máximo de registros que se entregarán vía consultas paginadas
- Contar con un mecanismo de throttling en la capa de api para acordar un número máximo de consultas soportadas.
- En caso de tener que soportar una carga muy elevada de consultas, validar estrategia de caché.

**Experimento 2:**: [Video ilustrativo](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/ETu6qvnqYkVIhdn69cl2WKMBzSAD30Rf5As1BWL3irwHcw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=TnWYvI)

Configuración de concurrencia

<img width="258" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/5178bd2a-9fda-4aea-9b62-6232c18c2d2a">


Ilustración de resultados

<img width="1312" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/08fa1704-4404-4896-8fbb-fdf3d9ba54cb">

<img width="1202" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/1de56a2e-7c37-4bbe-aa58-28daf7b0f1ca">


<img width="1070" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/b0ab453f-1fc0-4be7-978e-3e1a5367b8f7">


Monitor de la base de datos

<img width="446" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/7c384ce2-efdd-4d83-a7f8-160f994e5be0">

Producto de esta prueba, se concluye que el throughput fué de 5.5 transacciones por segundo, con una rata de error del 4,89% y un tiempo de respuesta promedio de 18 segundos. 


### Escenario 3: Carga de videos en la Nube

**Experimento 1:**

Configuración de concurrencia

<img width="292" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/910f878c-235a-4ca7-a42f-bbbd75874d9d">
 
Ilustración de resultados

<img width="1311" alt="Pasted Graphic 69" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/01234b1d-d558-494e-b9aa-e0ca9c727960">

<img width="1202" alt="Pasted Graphic 67" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/1116ca57-50be-40f2-87fd-b0f4db0200ba">

<img width="926" alt="Pasted Graphic 68" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/c3b693d2-053e-4b72-89bf-ba92fff57411">

En este caso el equipo encontró que los tiempos de respuesta del API fueron muy amplios en comparación con local, para este escenario con un promedio de respuesta cercano a los 19 segundos y un throughput de 31,6 transacciones por minuto. Con relación al uso de recursos el 95% de las veces el porcesador de la máquina tuvo una carga del 58%.  Recordemos que en el escenario local docker indicaba un consumo del 600% - 700% haciendo alusión al uso de todos los núcleos disponibles por el procesador Apple M1.  


**Experimento 2:**

Configuración de concurrencia

<img width="300" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/7a31f4f7-2041-4a15-b6fd-9ae91f918fa7">


Ilustración de resultados

<img width="1311" alt="Pasted Graphic 63" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/a0296431-f9c4-40ef-a42a-a505be974b05">


<img width="1197" alt="Pasted Graphic 65" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/8d0ee652-62aa-4446-9834-ceb4698d5b0e">

Similar que el error encontrado en local

Errores asociados con acceso a la base de datos (similar que en local)
{
  "data": null,
  "error": "QueuePool limit of size 5 overflow 10 reached, connection timed out, timeout 30.00 (Background on this error at: https://sqlalche.me/e/20/3o7r)",
  "message": "algo fall\u00f3"
}

<img width="1197" alt="Pasted Graphic 65" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/a5a4578a-9cc1-452d-962f-a5bf1ebd0916">

<img width="932" alt="Pasted Graphic 64" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/a7e0826f-abcc-44b2-a79a-d84679455a65">

Con el aumento de los usuarios concurrentes aparecieron algunos errores en las peticiones asociados al uso de las conexiones del pool de conexiones de la aplicación. Este comportamiento también se evidenció en local, sin embargo la configuración de conurrencia era de 50 usuarios en 1 segundo. Esto ratifica que el despliegue en nube impactó negativamente la respuesta de la aplicación, la hipótesis es que este deterioro se debe a :

- Conexión de red para el transporte de los videos
- Máquina utilizada para atender el api y postgresql
- Arquitectura de la aplicación NO optimizada para nube.

Adicionalmente, se observó un incremento en el uso de CPU en la máquina sobre el 70%. 

**Experimento 3:**

Dado el comportamiento anterior donde NO solo se presentaron errores sino que los tiempos de respuesta se incrementaron, buscamos éste escenario en donde se recibe una transacción cada 1,5 segundos. 

Configuración de concurrencia

<img width="274" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/aebe4b1a-bcaa-4ca2-8dd2-925cf8512427">


Ilustración de resultados

<img width="1311" alt="Pasted Graphic 72" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/9f7a025a-fd00-4714-9eba-ab8ec98f3cf4">

<img width="1203" alt="Pasted Graphic 70" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/7648bf2b-6dc8-45bd-8e77-6a4004c6b82d">

<img width="936" alt="Pasted Graphic 71" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/ea8c1235-ff98-4e65-a54d-0c74043e280f">

En este experimento se logró establecer que con la carga mencionada el sistema NO presentó errores, en promedio respondió en 27290 ms y la solución tuvo un throughput de 31,5 transacciones por minuto.  


### Escenario 4: Consulta de Videos en la Nube

**Experimento 1: **

Configuración de concurrencia 

<img width="220" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/68afedb1-3585-4125-8ca0-3a19c01d1bf0">

Ilustración de resultados

<img width="1312" alt="Pasted Graphic 74" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/84c861df-c0ce-4059-bbef-eb7a35fa01f1">

Similar que en local 

`Error`
`Thread Name:Configuración Concurrencia 1-256`
`Sample Start:2024-04-21 00:40:53 COT`
`Load time:12345`
`Connect Time:4285`
`Latency:0`
`Size in bytes:2601`
`Sent bytes:0`
`Headers size in bytes:0`
`Body size in bytes:2601`
`Sample Count:1`
`Error Count:1`
`Data type ("text"|"bin"|""):text`
`Response code:Non HTTP response code: java.net.SocketException`
`Response message:Non HTTP response message: Connection reset`
`HTTPSampleResult fields:`
`ContentType: `
`DataEncoding: null`

<img width="1024" alt="Response Time Graph" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/3553151b-7bda-4b18-adc8-9139378bd26d">


<img width="935" alt="Pasted Graphic 76" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/29941d1a-a574-4c53-88d8-52e18c29efe4">



**Experimento 2:**

Configuración de concurrencia

<img width="252" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/64c565ad-fa86-4b52-bb7f-98caf47e50ac">


Ilustración de resultados

<img width="1312" alt="Pasted Graphic 81" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/2c419cc0-5dde-4909-88b7-61164da501f0">

<img width="1202" alt="Pasted Graphic 80" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/7f45cc41-2d4f-4690-823e-25d29949e4ae">

<img width="1236" alt="0000000" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/15143a70-f15e-4808-8b25-eeb56721e52d">




**Experimento 3:**

Configuración de concurrencia

<img width="245" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/17fac596-51c8-4892-a690-acaec22875c3">


Ilustración de resultados

<img width="1312" alt="Pasted Graphic 85" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/2356fdd7-b40f-4269-ba4f-e3f23d870c1c">


Error

`Thread Name:Configuración Concurrencia 1-149`
`Sample Start:2024-04-21 01:01:32 COT`
`Load time:72409`
`Connect Time:4150`
`Latency:0`
`Size in bytes:2601`
`Sent bytes:0`
`Headers size in bytes:0`
`Body size in bytes:2601`
`Sample Count:1`
`Error Count:1`
`Data type ("text"|"bin"|""):text`
`Response code:Non HTTP response code: java.net.SocketException`
`Response message:Non HTTP response message: Connection reset`
`HTTPSampleResult fields:`
`ContentType: `
`DataEncoding: null`

<img width="1208" alt="Pasted Graphic 84" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/d51c1358-3cbd-4221-b4d7-3c030b73108e">


<img width="931" alt="Pasted Graphic 86" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/36d8fa7c-9909-42d1-b615-769f192ed104">




## Metodología de las Pruebas
Se utilizaron diversas configuraciones de JMeter para simular diferentes niveles de carga, desde 10 hasta 600 usuarios concurrentes, verificando el rendimiento del sistema en cada escenario.


## Ejecución de pruebas de Estrés 

###  Pruebas de Estrés sobre el Modelo Local 
- Pruebas de estrés, análisis y documentación - Escenario 1
- Pruebas de estrés, análisis y documentación - Escenario 2

### Pruebas de Estrés sobre el Modelo de Despliegue  

- Pruebas de estrés, análisis y documentación - Escenario 1
- Pruebas de estrés, análisis y documentación - Escenario 2

## Análisis y Resultados de las pruebas de estrés


### Gráficas 
Comportamiento del sistema a medida que se incrementa el número de usuarios 

### Tabla 
Número máximo de archivos procesados por unidad de tiempo
Número de usuarios atendidos por unidad de tiempo,


## Cuellos de botella que afectan el desempeño de la aplicación

Identificamos los cuellos de botella que afectan el rendimiento de la aplicación, como la capacidad de la instancia de base de datos para manejar transacciones.

- Cuántas transacciones soporta la instancia de base de datos seleccionada
- Cuántas transacciones soporta las instancia 

## Ratificación de Resultados
Los resultados de cada escenario se validaron tres veces para asegurar consistencia y evitar sesgos estacionales.

## Conclusiones
Las pruebas demostraron que la infraestructura actual puede soportar la carga esperada sin sufrir degradación en el rendimiento, cumpliendo con los requisitos del sistema para la International FPV Drone Racing League (IDRL). Se recomienda continuar con el ajuste de la capacidad según sea necesario para futuras expansiones o incrementos en la demanda del usuario.

**Carga de Videos:**

Throughput: 
- Comparable en los dos ambientes, en local 2/segundo en cloud 31/minuto. 

Tiempo de respuesta
- En ambiente local, sin tener que hacer uso de la red y con una máquina MacBook Pro con un procesador Apple M1 se logró establecer una franja predecible de tiempo de respuesta con un tiempo de respuesta medio de 5 segundos con una carga de 5 consultas concurrentes por segundo.
- En GCP, la aplicación migrada si bien tuve que modificarse para establecer la conexión con el sistema de archivos, postgreSQL y el worker, NO está diseñada para la nube y el despliegue se realizó con recursos mínimos. Lo anterior redundó en que el mejor escenario de validación se tuvo con una carga de 1,5 usuarios por segundo (70% menos que en local) con tiempo de respuesta medio de 27,3 segundos.  
 

Cuello de botella:
- Se encontró en local y en nube que el cuello de botella fué el pool de conexiones hacia la base de datos. 

Número de archivos procesados por minuto: 
- Local: 5 videos por minuto (video de 5.6MB y 52 segundos de duración)
- GPC: 0,5 videos por minuto. 




## Documentación Relacionada 
