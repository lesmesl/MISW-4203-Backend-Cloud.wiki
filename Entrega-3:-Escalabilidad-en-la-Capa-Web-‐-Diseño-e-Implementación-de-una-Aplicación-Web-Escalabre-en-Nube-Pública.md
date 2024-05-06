# Entrega 3: Escalabilidad en la Capa Web - Diseño e Implementación de una Aplicación Web Escalabre en Nube Pública 

## Objetivos
- Conocer y aplicar consideraciones técnicas para escalar la capa web de una aplicación en infraestructura IaaS pública.
- Implementar políticas de autoscaling y utilizar un balanceador de carga para distribuir la carga entre los servidores web.
- Configurar y utilizar almacenamiento de objetos para cumplir con los requisitos de una aplicación web escalable.
- Realizar pruebas de estrés en los servidores web.

## Objetivos de la Entrega 3

En esta entrega, nos concentramos en escalar la capa web de la aplicación para la International FPV Drone Racing League (IDRL). Aseguramos que la aplicación pueda manejar eficientemente un volumen creciente de tráfico y demandas de procesamiento mediante la implementación de políticas de autoscaling, uso de balanceadores de carga y configuración de almacenamiento en la nube escalable.

## Modelo de Despliegue - Escalabilidad en la Capa Web

- **Compute Engine**: Usado para el servidor web y worker. Las instancias cuentan con 2 vCPU, 2 GiB en RAM y 20 GiB en almacenamiento.
- **Cloud SQL**: Almacena los datos de la aplicación en una base de datos relacional.
- **Cloud Storage**: Almacena los videos originales y los procesados.
- **Cloud Monitoring**: Monitorea las instancias y otros servicios empleados.
- **Autoscaling**: Escala la capa web según la demanda de usuarios.
- **Load Balancers**: Distribuye la carga entre los diferentes servidores web.

## Actividades Requeridas

#### Despliegue de la aplicación con escalabilidad en la capa web
1. **Despliegue bajo una arquitectura recomendada para aplicaciones escalables sobre GCP.** 
   - Incorporar balanceador de carga y hasta 3 servidores web.
   - Definir políticas de autoscaling.
   - Parametrizar el servicio de balanceo de carga para ejecutar múltiples servidores web.
2. **Estrategia de autoscaling para servidores web** 
   - Definir e implementar una estrategia para que los servidores web escalen de manera automática
   - Establecer condiciones de escalamiento usando monitoreo,  auto-scaling y balanceo de cargas.
3. **Configuración de almacenamiento de objetos para videos de usuarios** 
   - Configurar un bucket en el servicio de almacenamiento de objetos para guardar los videos pertenecientes a los usuarios, tanto los originales como los procesados.
   - Modificar aplicaciones web y worker  tal que los archivos (cargados y editados) se dirijan al contenedor de objetos es decir para dirigir archivos al bucket de Cloud Storage.
   - Emplee cuentas de servicio para conectarse de forma segura
al bucket.
4. **Cumplimiento de requerimientos funcionales y despliegue del proyecto IDRL** 
   - Desplegar la instancia que soporta la capa worker
   - Desplegar la instancia que soporta el sistema de base de datos
   - Validar el funcionamiento de endpoints definidos en la primera entrega.

* [Video Sustentación Semanas 4 – 5: Entrega 3 - Diseño e Implementación de una Aplicación Web Escalable en la Nube Pública – Escalabilidad en la Capa Web](https://www.youtube.com/watch?v=-Xvuzik59Ms&ab_channel=LesmesWeb)

## Arquitectura de la Aplicación 
Detallamos la arquitectura implementada, analizamos los resultados de las pruebas de estrés y discutimos las estrategias para escalar la aplicación. Abordando las limitaciones encontradas durante el desarrollo y despliegue.

* **Arquitectura de la Aplicación**
  * [Pagina de la Wiki - Entrega 3: Arquitectura de la Aplicación](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-3:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))
  * [E3 - Video - Arquitectura de la Aplicación](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EWjA7jGgEo5JkeWVB-r--5IBsmiTgNZ1CCwof8_22-d5sA?e=OHEwlj)
  * [Diagrama de Despliegue Semana 4-5](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/1e3d3c76-c742-4ffb-9d47-4bebbab60d46)

## Detalles del Modelo de Despliegue - Escalabilidad en la Capa Web

Para asegurar que nuestra aplicación web pueda escalar efectivamente y manejar un aumento en la demanda de usuarios, se realizaron una serie de implementaciones técnicas centradas en la escalabilidad de la capa web. Aquí se detallan las configuraciones y servicios clave utilizados:

### Infraestructura como Servicio (IaaS) en Google Cloud Platform (GCP)

- **Servidores Web:** Utilizamos Compute Engine para desplegar los servidores web que alojan nuestra API REST. Se seleccionaron instancias con 2 vCPU y 2 GiB de RAM, configuradas para escalar automáticamente según la demanda.
- **Balanceadores de Carga:** Se configuró un balanceador de carga para distribuir el tráfico entrante entre los servidores web disponibles. Esto no solo optimiza la distribución de la carga, sino que también mejora la tolerancia a fallos y la disponibilidad general de la aplicación.
- **Autoscaling:** Se establecieron políticas de autoscaling basadas en métricas de rendimiento recogidas por Cloud Monitoring. Las instancias de servidor web pueden escalar hacia arriba o hacia abajo automáticamente, según los umbrales de CPU y memoria definidos.

### Almacenamiento y Gestión de Datos

- **Cloud SQL:** Para la gestión de datos, utilizamos Cloud SQL, una base de datos relacional gestionada que soporta autoscaling y proporciona alta disponibilidad y respaldo automatizado.
- **Cloud Storage:** Implementamos Cloud Storage para almacenar videos originales y editados. Esta solución de almacenamiento basada en objetos se escala automáticamente para manejar grandes volúmenes de datos sin intervención manual.

### Monitorización y Manejo de Recursos

- **Cloud Monitoring:** Configuramos Cloud Monitoring para supervisar continuamente el rendimiento de nuestros servidores web y otros recursos en la nube. Esto nos permite recibir alertas en tiempo real sobre cualquier problema de rendimiento o disponibilidad.
- **Políticas de Autoscaling Cuidadosas:** Establecimos políticas de autoscaling que evitan la escalabilidad excesiva y el gasto innecesario. Las alarmas de consumo y presupuestos están activadas para monitorear y controlar el uso de recursos.


## Implementación de Autoscaling y Balanceadores de Carga

Implementamos autoscaling para los servidores web utilizando los servicios de monitoreo proporcionados por Google Cloud Platform (GCP). Esto permite que la aplicación ajuste automáticamente la cantidad de recursos de cómputo en respuesta a las fluctuaciones en la demanda.


### Uso de Balanceadores de Carga

Se configura un balanceador de carga para distribuir la carga de trabajo entre los servidores web activos. Esto no solo mejora la eficiencia, sino que también aumenta la disponibilidad y la tolerancia a fallos de la aplicación.

## Configuración de Almacenamiento Escalable

Se estableció un sistema de almacenamiento de objetos en GCP para almacenar videos originales y procesados. Utilicé Cloud Storage para este propósito, asegurando que el almacenamiento pueda escalar sin problemas junto con la aplicación.

La implementación de autoscaling y balanceadores de carga ha mejorado significativamente la capacidad de la aplicación para manejar picos de demanda. La infraestructura de la nube ha demostrado ser flexible y eficaz para soportar las necesidades de la aplicación en crecimiento.


## Análisis de Capacidad

Realizamos pruebas de estrés exhaustivas para validar la capacidad de la aplicación de soportar cargas elevadas sin degradar el rendimiento. Estas pruebas fueron cruciales para ajustar nuestras políticas de autoscaling y configuraciones del balanceador de carga.

* **Análisis de Capacidad**
  * [**Pagina de la Wiki de Documentación - E3: Analisis de Capacidad**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-3:-An%C3%A1lisis-de-Capacidad)
     * [**Video de Escenario 1- Entrega 3**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EaPesB9r-btIoGh5TINIyEYBYoqD-uOyKetB8HUU_7dlxg?e=PS1b3N) 
     * [**Video de Escenario 2- Entrega 3**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EUR_6MJ2JI5MhUG23Rj8eOwBBxr4yB5-V2VzB-npi3vx2w?e=gk70sn)

### Implementación y Seguridad

- **Despliegue Continuo:** Usamos herramientas de integración y despliegue continuo para actualizar los servidores web sin tiempo de inactividad, aplicando las mejores prácticas existentes.
- **Seguridad:** Configuramos las instancias y los servicios para usar solo conexiones seguras y controlamos el acceso mediante el uso de roles y políticas de seguridad estrictas.

Estas configuraciones y prácticas aseguran que nuestra capa web no solo pueda escalar de manera efectiva para manejar aumentos en la demanda, sino que también mantenga altos estándares de rendimiento, seguridad y disponibilidad.


## Sustentación de Aplicación
[Video Sustentación Semanas 4 – 5: Entrega 3 - Diseño e Implementación de una Aplicación Web Escalable en la Nube Pública – Escalabilidad en la Capa Web](https://www.youtube.com/watch?v=-Xvuzik59Ms&ab_channel=LesmesWeb)