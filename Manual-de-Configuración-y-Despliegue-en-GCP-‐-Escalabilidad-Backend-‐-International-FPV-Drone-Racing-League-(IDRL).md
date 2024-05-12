# Manual de Configuración y Despliegue en GCP - Escalabilidad Backend - International FPV Drone Racing League (IDRL)

Se configura guía detallada para el desarrollo y despliegue del backend de la International FPV Drone Racing League (IDRL). Aquí se explican los recursos necesarios, las prácticas recomendadas, y los pasos para implementar una solución escalable y optimizada en Google Cloud Platform (GCP). 

* Manuales Previos 
  * [Manual Previo de la entrega 3 - Escalabilidad Capa Web](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Manual-de-Despliegue-%E2%80%90-Escalabilidad-en-la-Capa-Web)

## Índice

1. [Requisitos Previos](#1-requisitos-previos)
2. [Configuración del Entorno](#2-configuración-del-entorno)
3. [Despliegue de Recursos](#3-despliegue-de-recursos)
4. [Autoscaling y Optimización](#4-autoscaling-y-optimización)
5. [Monitoreo y Gestión](#5-monitoreo-y-gestión)
6. [Mejores Prácticas y Consideraciones Adicionales](#6-mejores-prácticas-y-consideraciones-adicionales)

## 1. Requisitos Previos

Antes de comenzar, asegúrate de cumplir con estos requisitos:

- Cuenta activa en Google Cloud Platform.
- Google Cloud SDK configurado para el proyecto adecuado.
- Backend empaquetado como un contenedor Docker listo para desplegar.
- Conocimiento básico de GCP y prácticas de DevOps.

## 2. Configuración del Entorno

* Documento Relacionado al Despliegue en GCP con Pub/Sub
  * [Documento PDF Manual Entrega 4 - Escalabilidad Backend](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/15287833/Documento.de.manual.de.despliegue.pub.sub.pdf)
  * [**Release API Entrega 4**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/releases/tag/v4.0) 

### 2.1 Iniciar un Proyecto

1. Crea un proyecto nuevo en [Google Cloud Console](https://console.cloud.google.com/) o selecciona uno existente.
2. Establece una política de nomenclatura clara para identificar y organizar los recursos en GCP.

### 2.2 Habilitar APIs Necesarias

1. Navega a "API & Services" -> "Library".
2. Habilita las siguientes APIs:
   - `Compute Engine API`
   - `Cloud SQL Admin API`
   - `Cloud Storage API`
   - `Cloud Pub/Sub API`
   - `Cloud Monitoring API`

### 2.3 Configurar IAM

1. Asigna roles específicos a los usuarios y cuentas de servicio para acceder a los recursos.
2. Usa el principio de "menor privilegio":
   - Crea cuentas de servicio para cada componente del backend.
   - Otorga permisos mínimos necesarios para cada cuenta.

## 3. Despliegue de Recursos

### 3.1 Instancias en Compute Engine

1. Crea un grupo de instancias manejado para los servidores web desde "Compute Engine" -> "Instance Groups".
2. Define una plantilla de instancia con:
   - 2 vCPUs
   - 2 GiB de RAM
   - 20 GiB de almacenamiento
3. Aplica un balanceador de carga para distribuir el tráfico entre las instancias:
   - Navega a "Load Balancing" y crea un balanceador HTTP(S) con un health check adecuado.
   - Asocia el grupo de instancias al balanceador.

### 3.2 Base de Datos en Cloud SQL

1. Navega a "Cloud SQL" y crea una instancia con el motor de base de datos preferido (MySQL o PostgreSQL).
2. Configura las reglas de acceso para permitir solo conexiones desde servidores autorizados.
3. Activa la replicación y las copias de seguridad automáticas para proteger la integridad de los datos.

### 3.3 Almacenamiento en Cloud Storage

1. Crea buckets desde "Cloud Storage" para guardar los videos subidos.
2. Establece permisos y reglas de seguridad para los directorios:
   - Otorga acceso solo a las cuentas de servicio necesarias.
   - Configura el acceso público a archivos si es necesario para una presentación segura.

### 3.4 Mensajería con Cloud Pub/Sub

1. Crea un tema para gestionar eventos de procesamiento de video.
2. Suscribe a los workers para activar el procesamiento en cuanto haya nuevos mensajes:
   - Navega a "Pub/Sub" y crea un nuevo tema.
   - Añade suscripciones para que los workers se activen automáticamente.
   - Suscribe a los workers para activar el procesamiento en cuanto haya nuevos mensajes.


## 4. Autoscaling y Optimización

### 4.1 Autoscaling para Compute Engine

1. Desde "Instance Groups", establece reglas de autoscaling basadas en el uso de CPU o la carga.
2. Define límites máximos y mínimos para el número de instancias.

### 4.2 Optimización de Workers

1. Configura autoscaling para workers de procesamiento desde "Instance Groups".
2. Ajusta umbrales para que se inicien nuevas instancias cuando sea necesario.

### 4.3 Réplica en Cloud SQL

1. Implementa réplicas de lectura para distribuir la carga.
2. Activa backups automáticos para proteger la integridad de los datos.

### 4.4 Caching de Videos

1. Implementa un sistema de caché para acelerar el procesamiento con **Cloud Memorystore**.
2. Configura una instancia para Redis que distribuya eficientemente la caché.

## 5. Monitoreo y Gestión

### 5.1 Métricas Personalizadas

1. Desde "Cloud Monitoring", crea un tablero (Dashboard) personalizado para monitorear:
   - Uso de CPU, memoria y almacenamiento.
   - Cola de Pub/Sub para detectar cuellos de botella.

### 5.2 Registro de Errores

1. Activa el registro detallado de errores y eventos en **Cloud Logging**.

### 5.3 Gestión de Costos

1. Configura informes periódicos para monitorear los costos desde "Billing".

## 6. Mejores Prácticas y Consideraciones Adicionales

### 6.1 Balanceador de Carga Global

1. Usa un balanceador de carga global con HTTPS para todas las conexiones.

### 6.2 Copia de Seguridad y Recuperación

1. Realiza copias de seguridad y pruebas de recuperación periódicamente para validar los datos.

### 6.3 Seguridad en la Base de Datos

1. Limita el acceso a la base de datos a través de reglas de firewall.

### 6.4 Permisos de IAM

1. Revisa los permisos de IAM regularmente para mantener la seguridad.

Sigue las pautas necesarias para replicar el entorno de backend para la IDRL, asegurando un rendimiento escalable y seguro en GCP. Para consulta de la Escalabildiad consulta las configuraciones en el [Manual Previo de la entrega 3 - Escalabilidad Capa Web](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Manual-de-Despliegue-%E2%80%90-Escalabilidad-en-la-Capa-Web)
