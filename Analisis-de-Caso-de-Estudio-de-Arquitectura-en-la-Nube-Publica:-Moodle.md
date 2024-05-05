# Analisis de Caso de Estudio de Arquitectura en la Nube Publica: Moodle 

# Informe de Arquitectura en la Nube para Moodle en GCP

## Introducción
Desde nuestro equipo la arquitectura diseñada para el despliegue escalable de Moodle en Google Cloud Platform (GCP) tiene como objetivo soportar 1,500 usuarios concurrentes y un total de 25,000 estudiantes para una institución universitaria que necesita migrar su infraestructura de Moodle a la nube pública en un plazo de 15 días.

## Requisitos del Sistema
Moodle es un sistema de gestión de aprendizaje que requiere una infraestructura robusta y escalable. Para este caso de estudio, los requisitos clave incluyen:

- Soporte para 1,500 usuarios concurrentes.
- Capacidad para gestionar un total de 25,000 estudiantes.
- Implementación del stack LAMP (Linux, Apache, MySQL, PHP).
- Múltiples servidores web para escalar
- Un sistema de archivos compartido (Ej. Mount con NFS) que DEBE ser compartido entre los
múltiples servidores web para almacenar archivos estáticos (js, css, jpg, etc.) y los archivos de los plugins instalados. Es decir, cada servidor web debe acceder a este sistema de archivos como si estuviera en su disco duro local.
- Base de datos relacional MySQL.
- Manejo de datos de sesión de la aplicación en sistemas como memcached/Redis.
- Manejo de datos de sesión de usuarios en sistemas como memcached/Redis.
- Ejecución de procesos periódicos (crons) para el envío de email en masa una vez al día.
- Almacenamiento de archivos dinámicos subidos por los usuarios finales.


## Diseño de Arquitectura
La arquitectura propuesta se ha diseñado para cumplir con los requisitos de escalabilidad y fiabilidad utilizando servicios gestionados en GCP. A continuación, se detallan los componentes de la arquitectura:

### 1. Google Compute Engine
- **Instancias de VM**: Uso de balanceadores de carga para gestionar múltiples instancias de servidores web y asegurar una distribución eficiente de la carga.
- **Tipo de instancia recomendado**: `e2-standard-4` (4 vCPUs, 16 GB de memoria), adecuado según las pruebas de estrés locales.
- **Uso**: Servidores para Moodle utilizando el stack LAMP.
- **Configuración**: Autoscaling para manejar variaciones en la demanda de acceso.
- **Especificaciones**: Instancias de tipo `e2-standard-4` para equilibrar costo y rendimiento.

### 2. Google Kubernetes Engine (GKE)
- **Contenedores para Moodle**: Automatización del despliegue, la gestión y la escalabilidad de los contenedores que ejecutan Moodle.
- **Autoescalado**: Configuración del autoescalado para adaptar los recursos automáticamente según la demanda.

### 3. Google Cloud SQL
- **Base de datos MySQL**: Uso de Cloud SQL para gestionar la base de datos de Moodle, aprovechando la escalabilidad y gestión automatizada del servicio. Instancia gestionada que asegura backups automáticos y mantenimiento.

### 4. Google Cloud Storage y Filestore
- **Sistema de archivos compartido**: Implementación de Google Filestore para un sistema de archivos NFS gestionado que permita compartir archivos estáticos y de plugins entre instancias.
- **Almacenamiento de archivos dinámicos**: Uso de Google Cloud Storage para los archivos subidos por los usuarios. Alta durabilidad y disponibilidad con acceso rápido a datos.

### Cloud Load Balancing
- **Uso**: Distribuir tráfico entre instancias de Compute Engine para balancear la carga.
- **Beneficios**: Mejora en la disponibilidad y la capacidad de respuesta del sistema.

### 5. Google Memorystore
- **Gestión de sesiones y caché**: Implementación de Redis a través de Google Memorystore para gestionar las sesiones de usuario y el caché de la aplicación. Gestión de sesiones y caché mediante Redis.

### 6. Cloud Scheduler y Cloud Tasks
- **Automatización de tareas cron**: Configuración de Cloud Scheduler y Cloud Tasks para manejar la ejecución de tareas cron, como los envíos de correos electrónicos programados.

### 7. Cloud Pub/Sub
- **Uso**: Manejar comunicaciones asíncronas para tareas como la ejecución de procesos cron.
- **Beneficios**: Desacoplamiento de servicios y escalabilidad en la gestión de eventos.

## Estrategias de Implementación y Operación
- **Despliegue Automático**: Utilización de CI/CD para actualizaciones y despliegues automáticos.
- **Monitoreo y Logging**: Uso de Cloud Monitoring y Cloud Logging para supervisar la salud del sistema y realizar diagnósticos.

## Supuestos y Consideraciones
- **Supuestos**: Alta demanda durante periodos de exámenes y registro, con picos esporádicos de acceso.
- **Consideraciones**: Implementación en una única zona de disponibilidad para cumplir con el requisito de no alta disponibilidad.
- **Latencia de red**: Consideramos que la latencia de red dentro de la misma zona de GCP es mínima y no afectará significativamente el rendimiento.
- **Variabilidad del tráfico**: Suponemos alta variabilidad del tráfico, especialmente durante periodos críticos como exámenes.


## Conclusión
La arquitectura diseñada proporciona una solución robusta y escalable para el despliegue de Moodle en GCP, asegurando que la institución pueda gestionar eficientemente los cursos con una alta demanda de usuarios concurrentes. Esta solución no solo mejora la capacidad y rendimiento del sistema actual, sino que también ofrece
