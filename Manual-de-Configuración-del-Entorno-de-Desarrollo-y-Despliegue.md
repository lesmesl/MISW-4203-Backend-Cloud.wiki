# Manual de Configuración del Entorno de Desarrollo y Despliegue

A continuación se proporcionan instrucciones detalladas para configurar el entorno de desarrollo y despliegue para el proyecto utilizando tecnologías como Docker, RabbitMQ y PostgreSQL. Por lo tanto, se gestiona una configuración consistente y reproducible, facilitando así el desarrollo y la colaboración entre los miembros del equipo. El código fuente se encuentra disponible en el [repositorio de GitHub](https://github.com/lesmesl/MISW-4203-Backend-Cloud).

## Índice

- [Requisitos Previos](#requisitos-previos)
- [Configuración del Entorno de Desarrollo](#configuración-del-entorno-de-desarrollo)
  - [Instalación de Dependencias](#instalación-de-dependencias)
  - [Configuración de la Base de Datos](#configuración-de-la-base-de-datos)
  - [Servicio de Mensajería con RabbitMQ](#servicio-de-mensajería-con-rabbitmq)
- [Despliegue de la Aplicación](#despliegue-de-la-aplicación)
  - [Uso de Docker Compose](#uso-de-docker-compose)
  - [Verificación de Servicios](#verificación-de-servicios)
- [Mantenimiento y Actualizaciones](#mantenimiento-y-actualizaciones)
- [Solución de Problemas](#solución-de-problemas)
- [Información Adicional y Comandos Útiles](#información-adicional-y-comandos-útiles)

## Requisitos Previos

Antes de comenzar la configuración, asegúrese de tener instalado lo siguiente:

- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/install/)
- [Git](https://git-scm.com/downloads)
- Un editor de código de su elección (por ejemplo, [VSCode](https://code.visualstudio.com/download))


## Configuración del Entorno de Desarrollo

### Instalación de Dependencias

#### Clone el repositorio del proyecto y navegue al directorio del proyecto:

```bash
git clone https://github.com/lesmesl/MISW-4203-Backend-Cloud.git
cd MISW-4203-Backend-Cloud
```

#### Despliegue de la Aplicación
* Use Docker Compose
* Despliegue todos los servicios necesarios para la aplicación utilizando Docker Compose:

```bash
docker-compose up -d
```
Este comando iniciará todas las configuraciones de servicio definidas en su docker-compose.yml, incluyendo su aplicación API, RabbitMQ y PostgreSQL.


#### Verificación de Servicios
Verifique que todos los servicios estén funcionando correctamente utilizando:
```bash
docker ps
```

#### Solución de Problemas
En caso de encontrar problemas, consulte los logs de los contenedores:
```bash
docker logs <nombre_del_contenedor>
```

#### Información Adicional y Comandos Útiles

```bash 
# Comando para eliminar contenedores, imágenes y volúmenes
docker-compose down -v --rmi all

# Liberar memoria si se bajarón los contenedores y sigue elevada pero borra todo
docker system prune -a --volumes

# Guia si windows se eleva la ram
https://medium.com/@ahmadsalahuddeen6017/how-to-resolve-high-ram-usage-by-vmmem-exe-when-running-docker-on-wsl-698c92018a9f

```

### Formato de json para probar manualmente el consumer
```json
    {
        "file_name": video_file.filename,
        "file_path": 'videos-uploaded/' + video_name,
        "user_id": current_user.id,
        "task_id": task.id,
        "video_id": video.id
    }
```
### Archivo .env
```json
SSL_CONNECTION=0
URI='amqp://admin:admin@localhost:5672'
CIPHER_KEY='ECDHE+AESGCM:!ECDSA'

PREFETCH_COUNT=1
PRODUCER_QUEUE=videoPublishQueue
EXCHANGE_QUEUE=videoExchange
ROUTING_KEY=videoKey

MAX_CONSUMER_RETRIES = 2
RETRY_DELEY_CONSUMER = 5
MAX_CONNECTION_RETRIES = 2
RETRY_DELAY_CONNECTION = 1
MAX_PUBLISH_RETRIES = 2
RETRY_DELAY_PUBLISH = 1
```

### Lista de videos verticales
https://www.pexels.com/video/a-woman-busy-writing-on-a-paper-4778723/





