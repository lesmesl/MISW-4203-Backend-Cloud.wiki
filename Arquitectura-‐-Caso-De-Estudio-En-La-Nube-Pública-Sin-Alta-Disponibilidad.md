# Arquitectura - Caso De Estudio En La Nube Pública Sin Alta Disponibilidad

**Grupo 16**
- Anderson Rodriguez
- Camilo Lesmes
- Pedro Buitrago
- Irina Sinning

**Computación en la Nube: Fundamentos y Arquitectura**  
**Maestría en Ingeniería de Software**

## Objetivo
- Documentar y definir una arquitectura sobre el proveedor de nube pública para una aplicación ya desarrollada.

## Descripción y Contexto de Caso de Estudio
Una institución universitaria enfrenta la necesidad urgente de desplegar el sistema de gestión de aprendizaje Moodle para apoyar la enseñanza en línea de 25,000 estudiantes, con requerimientos de hasta 1,500 usuarios concurrentes. Las limitaciones de la infraestructura actual permiten soportar solo 75 usuarios concurrentes, lo cual es insuficiente para las demandas previstas. El proyecto requiere una solución escalable en la nube que esté operativa en un plazo de 15 días.

## Requerimientos
Moodle es un sistema de gestión de aprendizaje que requiere una infraestructura robusta y escalable. Los requisitos clave incluyen:
- Soporte para 1,500 usuarios concurrentes.
- Capacidad para gestionar un total de 25,000 estudiantes.
- Implementación del stack LAMP (Linux, Apache, MySQL, PHP).
- Múltiples servidores web para escalar.
- Un sistema de archivos compartido (Ej. Mount con NFS) que DEBE ser compartido entre los múltiples servidores web para almacenar archivos estáticos (js, css, jpg, etc.) y los archivos de los plugins instalados. Cada servidor web debe acceder a este sistema de archivos como si estuviera en su disco duro local.
- Base de datos relacional MySQL.
- Manejo de datos de sesión de la aplicación en sistemas como memcached/Redis.
- Manejo de datos de sesión de usuarios en sistemas como memcached/Redis.
- Ejecución de procesos periódicos (crons) para el envío de email en masa una vez al día.
- Almacenamiento de archivos dinámicos subidos por los usuarios finales.

## Objetivos de Negocio
1. Asegurar la disponibilidad continua del sistema para evitar interrupciones que afecten la imagen institucional y posibles repercusiones legales.
2. Implementar una solución que ajuste los recursos utilizados a la demanda real para optimizar los costos operacionales.
3. Ofrecer una plataforma que funcione eficientemente bajo alta demanda para satisfacer y superar las expectativas de los estudiantes y el personal académico.

## Funciones Técnicas Clave
### Implementación del Stack LAMP (Linux, Apache, MySQL, PHP)
- Se configura el Stack LAMP en cada servidor para proporcionar el entorno operativo necesario para Moodle.

### Escalabilidad mediante Múltiples Servidores Web
- Se establecen múltiples servidores web para facilitar el escalado horizontal del sistema.

### Integración de un Sistema de Archivos Compartido
- Se implementa un sistema de archivos compartido, utilizando NFS, entre los servidores web.

### Gestión de la Base de Datos con MySQL
- Se utiliza MySQL para administrar todos los datos relacionados con Moodle.

### Optimización del Rendimiento con Memcached/Redis para Datos de Sesión
- Mejora de la experiencia del usuario y el rendimiento del sistema mediante la implementación de Memcached o Redis.

### Manejo de Datos de Sesión de Usuarios en Sistemas como Memcached/Redis
- Establecimiento del manejo de datos de sesión de la aplicación y los datos de sesión de los usuarios.

### Automatización de Tareas con Procesos Periódicos (Crons)
- Configuración de procesos cron para realizar el envío de emails en masa y otras tareas programadas.

### Almacenamiento Seguro para Archivos Dinámicos Subidos por los Usuarios
- Provisión de soluciones de almacenamiento para manejar de forma segura y eficiente los archivos subidos.



## Arquitectura Inicial de la Institución/Despliegue en Infraestructura Local
La implementación inicial se llevó a cabo en un solo servidor que albergaba una variedad de componentes y aplicaciones esenciales.

* **Arquitectura Inicial:** 
![image](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/0418f582-cd5f-4a5f-926f-bae18f4e0274)

La implementación inicial se llevó a cabo en un solo servidor que albergaba una variedad de componentes y aplicaciones esenciales, entre ellos:
•	Sistema de archivos.
•	Sistema de gestión de base de datos.
•	Administración del cache universal de Moodle.
•	Administración de sesiones de Moodle.
•	Administración del servidor de aplicaciones.
•	Administración de tareas cron periódicas.
•	Funcionalidades para el envío de correos electrónicos.
•	Gestión de la entrega de archivos dinámicos subidos por los usuarios.

Durante las pruebas de estrés específicas, establecieron que la infraestructura actual solo puede manejar aproximadamente 75 usuarios concurrentes en un servidor equipado con 4 núcleos de procesamiento y 16 GB de RAM. Al exceder este número de usuarios, el tiempo de respuesta de la aplicación aumento significativamente, llevando a un colapso del sistema y comprometiendo su disponibilidad. Debido a estas limitaciones y la necesidad de tener el sistema operativo en 15 días, el equipo decidió migrar y desplegar la aplicación en los servicios de AWS para asegurar la capacidad de manejar 1,500 usuarios concurrentes y evitar potenciales repercusiones negativas para la reputación de la institución y riesgos de litigios.


## Diseño de Arquitectura
La arquitectura propuesta se ha diseñado para cumplir con los requisitos de escalabilidad y fiabilidad utilizando servicios gestionados en GCP. A continuación, se detallan los componentes de la arquitectura:

Para garantizar una implementación eficaz y escalable de Moodle en Google Cloud Platform (GCP), se diseña una arquitectura de despliegue en una sola zona de disponibilidad. A continuación, se detallan los servicios específicos de GCP que se utilizarán y la configuración arquitectónica propuesta:


### Servicios de GCP a Utilizar
* **Google Compute Engine:** Configuracion de las instancias de VM. Contaran con autoscaling para manejar variaciones en la demanda de acceso. Instancias de tipo estándar para equilibrar costo y rendimiento.
* **Cloud SQL/MySQL:** Proporciona las capacidades de base de datos relacional necesarias para Moodle.  Uso de Cloud SQL para gestionar la base de datos de Moodle, aprovechando la escalabilidad y gestión automatizada del servicio. Instancia gestionada que asegura backups automáticos y mantenimiento.
* **Cloud Load Balancing:** Uso de balanceadores de carga para gestionar múltiples instancias de servidores web y asegurar una distribución eficiente de la carga entre múltiples instancias de Compute Engine para asegurar un rendimiento óptimo.
* **Cloud Storage:** Almacena archivos dinámicos subidos por los usuarios. Por lo cual se usara Google Cloud Storage para garantizar alta durabilidad y disponibilidad con acceso rápido a datos.
* **NFS Filestore:** Ofrece un sistema de archivos compartido para almacenar archivos estáticos y de plugins de Moodle accesibles por todas las instancias de servidores.
* **Redis-MemCache y Redis-Session MemoryStore:** Implementación de Redis a través de Google Memorystore. Gestiona la caché de datos y las sesiones de usuario, crucial para mejorar el rendimiento y la escalabilidad de la aplicación.
* **Cloud Functions:** Ejecuta código en respuesta a eventos específicos, gestionando tareas automatizadas como el envío de notificaciones por correo electrónico.
* **Cloud Scheduler:** Programa tareas recurrentes que son necesarias para la operación y mantenimiento de Moodle. En  este caso, para manejar la ejecución de tareas cron, como los envíos de correos electrónicos programados.
* **Cloud Pub/Sub: Facilita la comunicación asincrónica entre servicios y componentes de la arquitectura. En este modelo propuesto, maneja comunicaciones asíncronas para tareas como la ejecución de procesos cron.
* **Cloud DNS:** Gestiona la resolución de nombres de dominio para dirigir correctamente las solicitudes de los usuarios.
* **Cloud IAM:** Controla el acceso y la autenticación a los servicios de GCP.
* **Cloud Loggin:** Recopila y analiza logs de todos los servicios y componentes en la arquitectura, proporcionando insights cruciales para el monitoreo del rendimiento. 
* **Cloud Monitoring:** Supervisa el rendimiento de todos los servicios y componentes utilizados en la arquitectura. Este servicio es fundamental para obtener métricas en tiempo real sobre la utilización de recursos. 


### Descripción de la Arquitectura Detallada de Despliegue para el Entorno de Producción sin Alta Disponibilidad que Utiliza Una Única Zona

- La arquitectura diseñada para Moodle en GCP se configura en una sola zona de disponibilidad, "us-east1-a", para concentrar los recursos y simplificar la gestión mientras se satisfacen los requisitos de rendimiento y costo. A pesar de no implementar una configuración de alta disponibilidad, se ha priorizado la escalabilidad y la seguridad mediante el uso estratégico de autoscaling y reglas de firewall adecuadas para proteger los recursos.

- Las instancias de Compute Engine se escalan automáticamente a través de un grupo de autoescalado basado en la carga, asegurando que Moodle pueda manejar hasta 1,500 usuarios concurrentes sin degradación de rendimiento. Cada servidor accede a una base de datos MySQL gestionada por Cloud SQL, que está optimizada para transacciones rápidas y alta disponibilidad dentro de la configuración de una sola zona.

- Para la gestión de sesiones y caché, se utiliza Redis, dividido en dos servicios específicos para manejar los datos de sesión y los datos de caché, respectivamente, lo que permite un tiempo de respuesta rápido y una experiencia de usuario mejorada incluso bajo carga pesada.

## Diagrama de Arquitectura 

En respuesta a la necesidad de la institución universitaria de implementar una solución de gestión de aprendizaje que pueda soportar una carga significativa de usuarios, se ha diseñado una arquitectura en la nube pública utilizando Google Cloud Platform (GCP). Por consiguiente, se detalla la arquitectura propuesta que aborda las necesidades de escalabilidad, rendimiento, y seguridad para soportar hasta 1,500 usuarios concurrentes y un total de 25,000 estudiantes.
- **Diagrama de Despliegue:**  Consulte para mas detalle [** Enlace Imagen Detallada Link**](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/Ebia22SIT_RLhQLQjL5r5KkBjuWKBxWAQxLqDjH-Bktfuw?e=cEKyTJ)
- ![Diagrama de despliegue drawio](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/e1a4d576-29fe-4db6-990e-fa27d64f4dd9)

* El diagrama presenta la arquitectura de despliegue de Moodle en Google Cloud Platform, diseñada para optimizar el rendimiento y la seguridad en una sola zona de disponibilidad (us-east1-a).

* API Gateway gestiona todas las solicitudes de usuario, asegurando un acceso controlado y seguro mediante Cloud IAM, que autentica y autoriza a los usuarios. Cloud DNS maneja la resolución de nombres de dominio, mientras que Cloud Load Balancing equilibra el tráfico entre múltiples instancias de Compute Engine. Estas instancias se autoescalan según la carga, ofreciendo flexibilidad y eficiencia operativa.

* Para el almacenamiento, Cloud SQL/MySQL proporciona las capacidades de base de datos relacional, NFS Filestore aloja archivos estáticos y de plugins accesibles por todas las instancias de servidor, y Cloud Storage guarda archivos dinámicos subidos por los usuarios.

* El manejo de caché y sesiones se realiza a través de Redis-MemCache MemoryStore y Redis-Session MemoryStore, mejorando la velocidad y el rendimiento. Cloud Functions ejecuta tareas automatizadas y Cloud Scheduler gestiona tareas periódicas. La comunicación entre servicios se facilita mediante Cloud Pub/Sub.

* Finalmente, Cloud Logging y Cloud Monitoring proporcionan supervisión y registro detallado de todos los componentes, asegurando una gestión eficiente y proactiva del sistema.

##### Condiciones  del diseño de aquitectura 
* Se proriza una posible la escalabilidad horizontal dentro de una única zona para manejar aumentos en la demanda de usuarios.
* Las medidas de seguridad, incluyendo el uso de Cloud IAM y reglas de firewall, son esenciales para proteger los datos de los usuarios y la integridad del sistema.
* La implementación propuesta busca equilibrar el rendimiento y los costos operativos mediante el uso de autoescalado y servicios gestionados para adaptar los recursos utilizados a la demanda real.
* Se considera que el diseño facilitará el mantenimiento y la operatividad del sistema mediante la automatización de tareas recurrentes y el monitoreo continuo.

#####  Suposiciones del diseño de arquitectura 
* Se supone que la carga de 1,500 usuarios concurrentes es un pico representativo y regular durante el periodo académico.
* Se asume que los servicios de GCP empleados serán estables y disponibles durante el periodo de despliegue y operación del sistema.
* Se presupone que el personal técnico posee las habilidades necesarias para implementar y gestionar la arquitectura descrita sin requerir formación adicional significativa.
* Se supone que todos los usuarios finales tienen un acceso a internet estable y suficiente para interactuar efectivamente con la plataforma Moodle.

##### En el diseño de la arquitectura se refleja los elementos asociados a la ubicación de los recursos como regiones, zonas de disponibilidad. 

  - En la arquitectura diseñada para la implementación de Moodle en Google Cloud Platform (GCP), centralizamos todos los recursos críticos en la región us-east1, específicamente en la zona de disponibilidad us-east1-a. Esta decisión estratégica nos permite concentrar la infraestructura en una única zona geográfica, simplificando la gestión y optimizando la respuesta del sistema, manteniendo a la vez el control sobre los costos. Aunque la elección de una sola zona de disponibilidad puede limitar la alta disponibilidad, resulta adecuada para cumplir con los requisitos de rendimiento establecidos, considerando el presupuesto y el tiempo disponible. Implementamos un grupo de autoescalado en esta zona que ajusta dinámicamente el número de instancias de Compute Engine según la demanda de tráfico, garantizando así un manejo eficiente de hasta 1,500 usuarios concurrentes y manteniendo el sistema operativo bajo cargas elevadas sin comprometer la estabilidad o el rendimiento.



## Control de Cambios
| ID | Tipo de Cambio | Cambio Propuesto | Impacto Potencial | Decisión Tomada |
|----|----------------|------------------|-------------------|-----------------|
| 001| Arquitectura   | Implementación de Cloud DNS para gestión de nombres | Mejora la resolución de nombres y el rendimiento de acceso al sistema | Aprobado, implementar Cloud DNS |
| 002| Seguridad      | Añadir reglas adicionales a Cloud Firewall | Aumenta la protección contra accesos no autorizados y ataques | Aprobado, actualizar reglas de Cloud Firewall |
| 003| Rendimiento y Escalabilidad | Ajuste de parámetros en Cloud Load Balancing | Optimiza la distribución del tráfico y mejora la capacidad de respuesta | Aprobado, ajustar configuración del balanceador de carga |
| 004| Gestión de Datos | Cambio de configuración en Redis-MemCache MemoryStore | Mejora el manejo de la caché y el rendimiento general del sistema | Aprobado, optimizar configuración de Redis |
| 005| Automatización  | Implementación de Cloud Scheduler para tareas cron | Garantiza la ejecución eficiente de tareas programadas | Aprobado, proceder con la implementación de Cloud Scheduler |


## Entregables 
* [**Documento Arquitectura - Caso De Estudio En La Nube Pública Sin Alta Disponibilidad - Grupo 16.pdf**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/15215295/Arquitectura.-.Caso.De.Estudio.En.La.Nube.Publica.Sin.Alta.Disponibilidad.-.Grupo.16.pdf)
* [**Diagrama de Despliegue**](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/Ebia22SIT_RLhQLQjL5r5KkBjuWKBxWAQxLqDjH-Bktfuw?e=cEKyTJ)
* [**Video Sustentación - Arquitectura - Caso De Estudio En La Nube Pública Sin Alta Disponibilidad**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EcvuzAOJ_o9JrMFOtkrMo3oBIRLtiChDxcVcIBbrsGYIrA?e=vBDNqY)



