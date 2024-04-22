# Manual de Migración de la Aplicación y despliegue GCP 

Para el proyecto International FPV Drone Racing League (IDRL), después de desarrollar el backend, gestionaremos el proceso de migración de la aplicación web a Google Cloud Platform. Utilizamos Compute Engine para alojar el servidor web, el componente worker y el servidor NFS, mientras que Cloud SQL servirá para gestionar la base de datos.

## Objetivos

- Desplegar la aplicación web en servidores virtuales en GCP.
- Configurar un servicio de base de datos gestionado con Cloud SQL.
- Asegurar que todos los componentes estén correctamente configurados y comunicados.

## Requisitos Previos

  - Cuenta de Google Cloud Platform configurada.
  - Acceso a Google Cloud SDK instalado localmente.
  - [Repositorio del Código fuente de la aplicación](https://github.com/lesmesl/MISW-4203-Backend-Cloud.git)
  - Seguir los pasos del manual de configuracion para levantar el [Proyecto - Readme](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/README.md)
  - Para levantar el proyecto localmente realice los pasos del manual de configuracion en la [rama local](https://github.com/lesmesl/MISW-4203-Backend-Cloud/tree/feat/local) 
  - Para levantar el proyecto en GCP realice los pasos del manual de configuracion en la [rama/gcp-migration](https://github.com/lesmesl/MISW-4203-Backend-Cloud/tree/feat/gcp-migration) o en [rama main](https://github.com/lesmesl/MISW-4203-Backend-Cloud/tree/main) 


## Detalle y Paso a Paso
[**Detalle y paso a paso**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/15056679/Migrando.Proyecto.a.GCP.pdf)

## Paso 1: Configuración del Proyecto en GCP 

1. **Establecer el proyecto GCP:**
   ```bash
   gcloud config set project  uniandes-420701


2. Crear una red VPC: En "VPC network" > "VPC networks" > "Create VPC network". Se configuraron las subredes adecuadas para asegurar la conectividad entre componentes.

## Paso 2: Configuración de Google Compute Engine
* **Web Server & Worker Setup**
1. Se crearon instancias de Compute Engine: En "Compute Engine" > "VM instances" > "Create instance".
  - Se configuraron cada instancia con las siguientes especificaciones:
    * Tipo de máquina: e2-standard-2 (2 vCPUs, 2 GiB de RAM)
    * Disco de arranque: Imagen de SO (e.g., Ubuntu 20.04)
    * Permitir tráfico HTTP y HTTPS.
2. Se instalaron dependencias:
    * SSH en cada instancia y configurar el entorno necesario (nginx, Python, etc.).
    * Desplegar la aplicación web y se configura posteriormente el worker y Rabbit.

* **NFS Server Setup**
1. Se configura el servidor NFS(file-server):
    * Se creo una instancia pequeña para NFS.
    * Se instalo y configuro NFS para compartir archivos entre el Web Server y el Worker.


## Paso 3: Configuración de Cloud SQL
1. Crear una instancia de Cloud SQL:
    - Se crea instancia para "SQL" en el menú de navegación de GCP y seleccionar "Create instance".
    - Se elige PostgreSQL como motor de base de datos.
    - Se configura con una instancia de desarrollo para minimizar costos.
    - Conectar la instancia de Cloud SQL con Compute Engine:
    - Utilizar el Cloud SQL Proxy o configurar el acceso directo a través de IPs autorizadas.


## Paso 4: Integración y Pruebas
   - Se actualizó para que la aplicación web y el worker utilicen las nuevas direcciones del servidor NFS y Cloud SQL. Se realizaron pruebas de conectividad y funcionalidad, verificando que todos los componentes se comuniquen correctamente.


