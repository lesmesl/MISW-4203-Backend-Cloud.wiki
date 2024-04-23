# Manual de Despliegue - Escalabilidad en la Capa Web

 Se gestionan y se mencionan los pasos necesarios para desplegar y escalar la capa web de nuestra aplicación en una infraestructura IaaS pública utilizando Google Cloud Platform (GCP). Se cubren desde la configuración inicial hasta la implementación de políticas de autoscaling y balanceadores de carga.

## Requisitos Previos

Antes de comenzar el despliegue, asegúrate de tener lo siguiente:

- Acceso a una cuenta de Google Cloud Platform con los permisos necesarios.
- Herramientas de CLI de GCP instaladas, como gcloud y gsutil.
- Credenciales de GCP configuradas para acceso programático.

## Configuración de la Infraestructura

### 1. Configuración de Compute Engine

- **Crear Instancias de VM**: Configura tres instancias de máquinas virtuales en GCP que servirán como servidores web.
  - Tipo de máquina: e2-medium (2 vCPUs, 4 GB de memoria).
  - Imagen del sistema operativo: Ubuntu 20.04 LTS.
  - Zona: us-central1-a (ajusta según tu preferencia).

### 2. Configuración de Cloud SQL

- **Base de Datos**: Establece una instancia de Cloud SQL para manejar las bases de datos relacionales.
  - Tipo de instancia: db-n1-standard-1.
  - Motor de base de datos: PostgreSQL 12.
  - Habilita backups automáticos y configuraciones de alta disponibilidad.

### 3. Configuración de Cloud Storage

- **Buckets de Almacenamiento**: Crea un bucket en Cloud Storage para almacenar los videos de los usuarios.
  - Nombre del bucket: `nombre-proyecto-videos`.
  - Configuración de acceso: Privado, con acceso controlado a través de cuentas de servicio.

## Autoscaling y Balanceo de Carga

### 1. Configuración del Autoscaling

- **Autoscaling de Compute Engine**: Configura el autoscaling para las instancias de VM, basado en la CPU o la carga de red.
  - Configura la política de autoscaling para que el número de instancias varíe entre 3 y 10, según la demanda.

### 2. Configuración del Balanceador de Carga

- **Balanceador de Carga HTTP(S)**: Implementa un balanceador de carga para distribuir las solicitudes entre las instancias de VM.
  - Crea un grupo de instancias no administrado y añádelo al balanceador de carga.
  - Configura las reglas de forwarding para dirigir el tráfico HTTP y HTTPS.

## Despliegue de la Aplicación

- **Código Fuente**: Clona el repositorio del código fuente en cada servidor utilizando Git.
- **Instalación de Dependencias**: Ejecuta `npm install` o `pip install`, dependiendo del stack tecnológico, para instalar todas las dependencias necesarias.
- **Configuración de Variables de Entorno**: Establece las variables de entorno necesarias para la conexión con servicios de GCP y otros ajustes de configuración.

## Pruebas y Verificación

- **Pruebas de Funcionamiento**: Verifica que la aplicación funciona correctamente en cada instancia.
- **Pruebas de Carga**: Utiliza herramientas como Apache Benchmark o JMeter para realizar pruebas de carga y asegurar que el autoscaling y el balanceo de carga funcionan como se espera.

## Notas Adicionales

- Asegúrate de monitorear el consumo y los costos asociados en GCP para evitar exceder el presupuesto asignado.
- Considera la posibilidad de implementar políticas de seguridad adicionales, como firewalls y reglas de IAM.

## Conclusión

Siguiendo estos pasos, puedes desplegar y escalar eficazmente la capa web de la aplicación en GCP, garantizando un rendimiento óptimo y una gestión eficiente de la carga.
