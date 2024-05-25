# Manual de Despliegue - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública

Este manual tiene como objetivo guiarte a través del proceso de migración de una aplicación web a una plataforma PaaS (Platform as a Service) en la nube pública, utilizando Google Cloud Run como proveedor. A continuación, se detallan las actividades necesarias para lograr un despliegue exitoso y las consideraciones técnicas a tener en cuenta.

## Configuraciones de Entregas Previas 

### Configuración y Despliegue de la Capa Web en Google Cloud Run
- **Cuenta y Proyecto en GCP**: Se creó una cuenta en Google Cloud Platform (GCP) y se configuró un nuevo proyecto.
- **Google Cloud SDK**: Se configuró Google Cloud SDK en las máquinas locales.
- **Dockerfile**: Se creó un Dockerfile para la aplicación web.
- **Imagen de Docker**: Se construyó la imagen de Docker y se subió a Google Container Registry.
- **Despliegue en Cloud Run**: Se desplegó la aplicación web en Google Cloud Run y se verificó su funcionamiento correcto.

### Configuración y Despliegue de la Capa Worker en Google Cloud Run
- **Pasos Similares a la Capa Web**: Se siguieron pasos similares a los descritos para la capa web.
- **Configuración de Workers**: Se configuraron los workers para que procesen tareas en segundo plano.

### Configuración de un Servicio de Almacenamiento SQL en GCP
- **Instancia de Cloud SQL**: Se crean instancias de Cloud SQL.
- **Configuración de Base de Datos**: Se configuraron la base de datos y los usuarios necesarios.
- **Modificación de la Aplicación**: Se modificó la aplicación para que utilice la nueva base de datos y se aseguraron conexiones seguras.

### Configuración de un Servicio de Mensajería en GCP
- **Cloud Pub/Sub**: Se configuró Cloud Pub/Sub para la mensajería entre los servidores web y los workers.
- **Modificación de la Aplicación**: Se modificó la aplicación para que publique mensajes en un tópico de Pub/Sub y los workers los procesen.

### Configuración del Servicio de Almacenamiento de Objetos
- **Cloud Storage**: Se configuró Cloud Storage para almacenar los archivos de la aplicación.
- **Modificación de la Aplicación**: Se modificó la aplicación para que guarde y recupere archivos desde Cloud Storage.


## Manual de despliegue PaaS.pdf
* [Documento de manual de despliegue PaaS.pdf](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/15444574/Manual.de.despliegue.semana.8.pdf)

## Pasos Principales del Despliegue 

1. Debemos tener configurado el proyecto en la plataforma de Google Cloud Platform.
1. Debemos activar la consola (shell) de Google Cloud Platform.
1. Descargamos el archivo de despliegue que se ubica dentro del respositiorio de GitHub llamado `start_deploy.sh`

```bash 
# quitamos el blob de la url para descargar
curl -L -o start_deploy.sh https://raw.githubusercontent.com/lesmesl/MISW-4203-Backend-Cloud/feat/pub-sub/start_deploy.sh
```
4. Ejecutamos el archivo de despliegue dentro del servidor con el siguiente comando:

```bash
sh start_deploy.sh
```
5. Una vez desplegado es importante verificar que el API y Worker dentro de Cloud Run estén activos. Una forma de verificar es ejecutando los siguientes endpoint:
```bash 
# API
https://web-app-dpd6vwykta-uw.a.run.app/ping
# response: pong

# Consumer
https://worker-app-dpd6vwykta-uw.a.run.app/ping
# response: pong
https://worker-app-dpd6vwykta-uw.a.run.app/cosumer
# response: {"message": "hilo iniciado"}