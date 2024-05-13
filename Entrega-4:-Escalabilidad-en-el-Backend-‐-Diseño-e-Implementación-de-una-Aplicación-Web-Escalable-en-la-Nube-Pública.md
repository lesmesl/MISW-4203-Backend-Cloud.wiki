# Entrega 4: Escalabilidad en el Backend - Diseño e Implementación de una Aplicación Web Escalable en la Nube Pública 

## Objetivos
* Conocer las consideraciones técnicas que deben ser tenidas en cuenta para escalar una aplicación web sobre la infraestructura de un proveedor IaaS público.
* Definir una estrategia de despliegue de código y de inicio de los servidores (web y workers) para que la aplicación pueda operar y escalar bajo demanda sin que el administrador intervenga.
* Implementar políticas de autoscaling que permitan que los servidores web de la aplicación puedan escalar automáticamente (autoscaling + monitorización).
* Implementar políticas de autoscaling que permitan que los procesos en batch (workers) puedan escalar automáticamente (autoscaling + monitorización).
* Utilizar un balanceador de carga que distribuya el volumen de peticiones entrantes entre los diferentes servidores web de la aplicación.
* Emplear un sistema escalable de paso de mensajes entre los servidores web y los workers, como es el caso de las colas.
* Ejecutar pruebas de estrés de la aplicación tanto para los servidores web como para los procesos que ejecutan trabajos en batch (workers).

## Objetivos de la Entrega 4
Esta entrega, se centró en mejorar la escalabilidad del backend de la aplicación web de la International FPV Drone Racing League (IDRL) implementada en la nube pública. Nuestro objetivo principal fue asegurar que la aplicación pueda manejar un aumento significativo en el tráfico y la carga de trabajo de manera eficiente sin intervención manual.

## Modelo de Despliegue - Escalabilidad en el Backend

Para asegurar que nuestra aplicación web pueda escalar eficientemente y manejar un aumento en la demanda de usuarios, hemos implementado una serie de servicios y configuraciones críticas. Estos cambios permitieron que la aplicación responda de manera efectiva a las necesidades operativas y de negocio:

* **Compute Engine:** Ejecuta el servidor web, worker y el almacenamiento NFS. En instancias de cómputo con 2 vCPU, 2 GiB en RAM y 20 GiB en almacenamiento.
* **Cloud SQL:** Almacena de los datos de la aplicación en una base de datos relacional. 
* **Cloud Storage:** Almacenamiento de los videos originales y los procesados.
* **Cloud Monitoring:** Monitoreo de las instancias y los demás servicios empleados.
* **Autoscaling:** Escala la capa web según la demanda de usuarios.
* **Load Balancers:** Distribuye la carga entre los diferentes servidores web.
* **Cloud Pub/Sub:** Facilita la comunicación asíncrona entre los servidores web y los workers. Esta configuración permite una gestión eficiente de las solicitudes de procesamiento de videos. 


## Actividades Requeridas
- **Configuración del Balanceador de Carga:**
    * Se configuró el servicio de balanceo de carga para poder desplegar varios servidores web. Esta actividad se completó en la entrega anterior.
- **Estrategia de Autoscaling para Servidores Web:**
    * Se definió e implementó una estrategia para que los servidores web escalen de manera automática. Las condiciones de escalamiento se establecieron utilizando los servicios de monitoreo, autoscaling y balanceo de cargas. Esta actividad se completó en la entrega anterior.
- **Estrategia de Autoscaling para Workers:**
    * Se diseñó e implementó una estrategia para que los servidores de procesamiento de archivos (workers) escalen de manera automática. Las condiciones de escalamiento se establecieron utilizando los servicios de monitoreo, autoscaling y sistema de colas de mensajes.
- **Configuración de Cloud Pub/Sub:**
    * Se configuró el servicio de mensajes Cloud Pub/Sub, que ahora actúa como sistema de comunicación entre los servidores web y los procesos workers. Se realizaron las modificaciones necesarias para que los servidores web coloquen las solicitudes para procesar nuevos videos en una Cloud Pub/Sub y los workers extraigan los archivos de ella.
- **Alta Disponibilidad de la Capa Web:**
    * Se configuró la capa web (API REST) de la aplicación en alta disponibilidad. Para esto, se configuró el balanceador de carga y los nodos de manera que se despliegan sobre dos zonas de disponibilidad de GCP.
- **Cumplimiento de requerimientos funcionales y despliegue del proyecto IDRL:**
    * La aplicación web ahora satisface la totalidad de los requerimientos funcionales, garantizando su funcionalidad completa y adecuada para los usuarios finales.

* **Entregables:** 
  * [**Release del código - Entrega 4**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/releases/tag/v4.0)
  * [**Actualización de Postman**](https://www.postman.com/speeding-sunset-217733/workspace/public-idrl-api-uniandes/collection/5831053-9e42e5ab-53d2-4fc6-9081-d4d3a481e191)
  * [**Documentación de la aplicación Pagina Wiki E4: Escalabilidad en el Backend**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-4:-Escalabilidad-en-el-Backend-%E2%80%90-Dise%C3%B1o-e-Implementaci%C3%B3n-de-una-Aplicaci%C3%B3n-Web-Escalable-en-la-Nube-P%C3%BAblica)
  * [**Documento PDF Manual Entrega 4 - Escalabilidad Backend**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/15287833/Documento.de.manual.de.despliegue.pub.sub.pdf)
  * [**Documentación del conjunto de instrucciones necesarias para su ejecución - Manual de Configuración**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Manual-de-Configuraci%C3%B3n-y-Despliegue-en-GCP-%E2%80%90-Escalabilidad-Backend-%E2%80%90-International-FPV-Drone-Racing-League-(IDRL))
  * [**Video Sustentación Semana 6: Entrega 4 - Diseño e Implementación de una Aplicación Web Escalable en la Nube Pública – Escalabilidad en el Background**](https://www.loom.com/share/21bed97fa4bd46bf8f4097e307505747)


## Implementación de Autoscaling y Balanceadores de Carga

### Configuración de Autoscaling

Para optimizar la escalabilidad y eficiencia operativa, hemos implementado políticas de autoscaling tanto para los servidores web como para los workers. Estas políticas están diseñadas para monitorear continuamente la carga de trabajo y ajustar automáticamente la cantidad de recursos computacionales disponibles. El autoscaling se configura para escalar las instancias hacia arriba durante picos de demanda y reducirlas cuando la demanda disminuye, lo que permite un uso más eficiente de los recursos y reduce los costos operativos al evitar el sobreprovisionamiento.

### Utilización de Balanceadores de Carga

Hemos configurado un balanceador de carga de alta disponibilidad para distribuir las peticiones entrantes de manera uniforme entre los múltiples servidores web activos. Esta configuración mejora significativamente la resistencia y disponibilidad de la aplicación al eliminar puntos únicos de fallo y garantizar que la carga se maneje de manera equitativa, mejorando así la experiencia general del usuario y la estabilidad del sistema durante variaciones significativas de tráfico.

## Integración de Cloud Pub/Sub

Implementamos Cloud Pub/Sub para manejar la comunicación asincrónica entre los servidores web y los workers. Este sistema de mensajería es crucial para nuestras operaciones, especialmente para tareas que requieren un procesamiento intensivo de datos, como la edición y procesamiento de videos. Cloud Pub/Sub asegura que los mensajes se entreguen rápidamente y de manera confiable, facilitando un flujo de trabajo más fluido y eficiente entre los componentes distribuidos de nuestra aplicación.


## Documento de Arquitectura

En la pagina de la Wiki `E4-Arquitectura de la aplicación`, Se datallan la arquitectura refinada, incluyendo todas las configuraciones y componentes implementados para la escalabilidad. 

* **Arquitectura de la Aplicación**
 * [**Pagina de la Wiki - Entrega 4: Arquitectura de la Aplicación**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-4:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))
 * [**Diagrama de Despliegue Semana 6 - Link Imagen**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/5fbd2e07-ee27-4d56-9684-2ae411e9be10)
 * [**Video Entrega 4 - Arquitectura de la Aplicación**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EVM45HdGs6NJtkulXuZJBJIBWRR-Sy1BMXdSg-e65ZPUnA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=fMc5BO)

## Análisis de Capacidad

* Se realizaron pruebas de estrés rigurosas tanto para los servidores web como para los workers para validar la capacidad de escalado de la aplicación. Estas pruebas ayudaron a identificar y resolver cuellos de botella, asegurando que la aplicación pueda sostener un alto nivel de rendimiento bajo condiciones de carga intensa.

* En la pagina de la WIki se registra nuestra documentación al proporcionar una evaluación detallada del rendimiento y la escalabilidad de la aplicación, basada en datos recogidos durante las pruebas.

  * **Análisis de Capacidad**
     * [**Pagina Wiki Entrega 4 - Análisis de Capacidad**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-4:-An%C3%A1lisis-de-Capacidad-%E2%80%90-Escalabilidad-en-el-Backend-Dise%C3%B1o-e-Implementaci%C3%B3n-de-Una-Aplicaci%C3%B3n-Web-Escalable-en-la-Nube-P%C3%BAblica)
     * [**Sustentación Análisis Capacidad Carga Videos Parte 1 - Entrega 4**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EfO3KAqFZB9KuwdnBx0XNKwBlMcj0RLPwjHr4Birxz4MeQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=ixZAxd)
    * [**Sustentación Análisis Capacidad Carga Videos Parte 2 - Entrega 4**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/ERaiiTirk0BMsLoT5Q_f_jkByd6NYkNR1KA6AmzdXmfA6Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=gSir7c)
    * [**Sustentación Análisis Capacidad Carga Videos Parte 3 - Entrega 4**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EYZ1f2PteedHp2krJeCvAzQBR-zccGvViWyAVuvqYfH57w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=7DhVQr) 

## Conclusiones

El despliegue realizazado, las políticas de autoscaling, balanceo de carga  e implementacion de procesos con pub/sub han demostrado ser efectivas para soportar las demandas actuales y futuras de la aplicación. Este enfoque asegura que la IDRL pueda continuar expandiéndose y mejorando su servicio sin comprometer la calidad o la disponibilidad, preparándola para futuros retos y escalabilidad.





