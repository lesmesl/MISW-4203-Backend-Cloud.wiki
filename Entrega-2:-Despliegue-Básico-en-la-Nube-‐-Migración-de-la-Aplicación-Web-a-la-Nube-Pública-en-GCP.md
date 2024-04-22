# Entrega 2 - Despliegue Básico en la Nube - Migración de la Aplicación Web a la Nube Pública en GCP

### Objetivos
* Conocer cómo se realiza el despliegue de aplicaciones web sobre servidores virtuales que son ejecutados en un proveedor IaaS público.
* Configurar máquinas virtuales (instancias) utilizando Compute Engine de GCP, con el fin de ejecutar una aplicación web tradicional en los servicios de la nube pública de Google.
* Configurar diferentes tipos de roles de procesamiento sobre un proveedor IaaS, específicamente los referentes a Web Server, Worker y File Server.
* Configurar y utilizar un servicio de base de datos auto-administrado por un proveedor IaaS público como es el caso del servicio Cloud SQL disponible en GCP


### Preparación 
Analizamos documentación técnica y guías de implementación proporcionadas por GCP, específicamente para los servicios de Compute Engine y Cloud SQL, para garantizar una configuración óptima y adecuada de nuestra infraestructura en la nube.

### Actividades: 
* Actividades requeridas para la migración inicial de la aplicación
  **Nota:** Los pasos de creación de VM son los mismo para todos los demás. Se espera que el resultado final sea de la siguiente forma, para asegurar que la migración fue exitosa y a lo largo de la serie de pasos se ira armando esté resultado.
![[Pasted image 20240420001608.png]]
![[Pasted image 20240420001806.png]]
## Paso 1: Configurando RabbitMQ
### Crear maquina virtual
1. Ingresamos al servicio de compute Engine:
   ![[Pasted image 20240419001447.png]]
2. Le damos en la opción de: "Crear instancia" 
3. Le colocamos el nombre de rabbimq y asignamos la siguiente configuración, sobre una maquina Ubuntu 20 LTS:
   ![[Pasted image 20240418202641.png]]
### Instalar Docker y Docker compose
1. Ejecutar la maquina de rabbitmq haciendo clic en el boton de SSH   ![[Pasted image 20240418202755.png]]
2. Dentro de la maquina ejecutar los siguientes comandos para instalar docker:
```bash
$ sudo su
$ apt update
$ apt upgrade -y
$ apt install docker.io -y
# Validamos que docker quedo instalado
$ docker --version
```

3. Dentro de la maquina ejecutar los siguientes comandos para instalar docker compose:
```bash Instalar docker compose
$ sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose
# Validamos que docker compose está instalado
$ docker-compose --version
```
### Instalar Rabbitmq por Docker compose

1. Crear el archivo `docker-compose.yml` dentro del VM para construir el contenedor con la configuración de RabbitMQ
```bash
$ nano docker-compose.yml
```
2. Pegamos el siguiente código
```yml
version: '3'

services:
  rabbitmq:
    image: rabbitmq:3-management-alpine
    container_name: 'idrl-rabbit'
    ports:
      - 5672:5672
      - 15672:15672
    environment:
      - "RABBITMQ_DEFAULT_USER=admin"
      - "RABBITMQ_DEFAULT_PASS=admin"
    volumes:
      - ~/.docker-conf/rabbitmq/data/:/var/lib/rabbitmq/
      - ~/.docker-conf/rabbitmq/log/:/var/log/rabbitmq
```
3. Guardamos oprimiento `CTRL` + `O` y `Enter` (para guardar) y `CTRL` + `X` (para salir)
4. Construimos el contenedor
```bash
$ sudo docker-compose up -d
```
### Abrir puertos del VM
A continuación se explicara como generar una IP estática que no se vea afecta por cambios en la maquina virtual como pueden ser reinicio o apagados del servicio algo muy común si se trabaja con IP Efímeras:
1. Nos dirigimos al proyecto
2. Vamos a redes de VPC --> Direcciones IP
   ![[Pasted image 20240418234132.png]]
3. Seleccionamos "Reservar Dirección IP Externa Estática" y asegurarse de llenar los campos que cumplan con la región y adjunto especificando la vpc
   ![[Pasted image 20240418234159.png]]
   ![[Pasted image 20240418234713.png]
   ![[Pasted image 20240418234740.png]]
   Dando como resultado lo siguiente:
   ![[Pasted image 20240418234812.png]]
### Configuración del Firewall y prueba del servicio
A continuación se explica como tomar esa IP fija y exponer los puertos para que sean públicos y poder conectarse y evitar esté error
![[Pasted image 20240419001048.png]]

1. Ingresamos al Firewall, ubicándonos en el proyecto
   ![[Pasted image 20240419000011.png]]
2.  Ubicamos la red de entrada del VM que debe llamarse: rabbitmq o rabbitmq-in y la editamos
   ![[Pasted image 20240419001247.png]]
3.  Añadimos en rangos de IPV4 `0.0.0.0/0`
![[Pasted image 20240419001235.png]]
4. Guardamos y probamos: http://34.82.189.70:15672/
   ![[Pasted image 20240419001332.png]]

## Paso 2: Creación de la base de datos
1. Ingresamos al servicio de SQL y lo activamos
2. Creamos la siguiente base de datos
   ![[Pasted image 20240420002516.png]]
3. A medida que se van creando VM debemos añadir sus IP para que tengan acceso a la base de datos
   ![[Pasted image 20240420002551.png]]
4. Por ultimo guardamos la credenciales ya que estás serán usadas para el API y Worker
## Paso 3: Construyendo el API

1. Crearemos la VM llamada web-server
2. Clonamos el repositorio del proyecto que contiene el API. 
```bash
git clone https://github.com/lesmesl/MISW-4203-Backend-Cloud.git
```

3. Ingresaremos por SSH y nos ubicaremos en la carpeta del repositorio clonado

![[Pasted image 20240417213415.png]]

4. Dentro del directorio ejecutamos el siguiente script que creara las variables de entorno necesarias para que funcione con sus credencial de base de datos y enlace a Rabbitmq.

```bash
ENV_CONTENT="SSL_CONNECTION=0 URI=amqp://admin:admin@34.83.121.100:5672 CIPHER_KEY=ECDHE+AESGCM:!ECDSA PREFETCH_COUNT=1 RABBITMQ_DEFAULT_USER=admin RABBITMQ_DEFAULT_PASS=admin PRODUCER_QUEUE=videoPublishQueue EXCHANGE_QUEUE=videoExchange ROUTING_KEY=videoKey MAX_CONSUMER_RETRIES=5 RETRY_DELAY_CONSUMER=5 MAX_CONNECTION_RETRIES=7 RETRY_DELAY_CONNECTION=5 MAX_PUBLISH_RETRIES=5 RETRY_DELAY_PUBLISH=3 POSTGRESQL_DB=idrl POSTGRESQL_USER=postgres POSTGRESQL_PASSWORD=postgres POSTGRESQL_HOST=postgresql POSTGRESQL_PORT=5432 RUN_SERVER=true RUN_WORKER=false"

echo "$ENV_CONTENT" > .env
```

Tener en cuenta que se debe editar el archivo .env para agregar los valores correctos del `POSTGRESQL_HOST` y `POSTGRESQL_PASSWORD` que no se comparten en este tutorial por temas de seguridad y cuyos valores reales se deben obtener de la instancia de Cloud SQL.

Luego ejecutamos el docker compose para levantar los contenedores.

```bash
sudo docker compose up -d rabbitmq api 
```

Podemos confirmar que el API está corriendo revisando el ping del servidor

```bash
curl http://34.83.121.100/ping
```

## Paso 4: Construyendo el worker.
1. Crearemos la VM llamada web-serve
2. Clonamos el repositorio del proyecto que contiene el worker. 
```bash
git clone https://github.com/lesmesl/MISW-4203-Backend-Cloud.git
```

Después de clonar el repositorio debemos tener la carpeta del proyecto en la raíz del compute engine.

![[Pasted image 20240417213415.png]]

Dentro del directorio del proyecto procedemos a migrar el worker, para ello primero creamos el archivo de variables de entorno, ejecutando el siguiente script.

```bash
env_values=$(cat <<END SSL_CONNECTION=0 URI=amqp://admin:admin@34.168.209.70:5672 CIPHER_KEY=ECDHE+AESGCM:!ECDSA PREFETCH_COUNT=1
RABBITMQ_DEFAULT_USER=admin
RABBITMQ_DEFAULT_PASS=admin
PRODUCER_QUEUE=videoPublishQueue EXCHANGE_QUEUE=videoExchange ROUTING_KEY=videoKey MAX_CONSUMER_RETRIES=5 RETRY_DELAY_CONSUMER=5 MAX_CONNECTION_RETRIES=7 RETRY_DELAY_CONNECTION=5 MAX_PUBLISH_RETRIES=5
RETRY_DELAY_PUBLISH=3
POSTGRESQL_DB=idrl POSTGRESQL_USER=postgres POSTGRESQL_PASSWORD=postgres POSTGRESQL_HOST=postgresql POSTGRESQL_PORT=5432
RUN_SERVER=false  
RUN_WORKER=true END ) 

echo "$env_values" > .env
```

Tener en cuenta que se debe editar el archivo .env para agregar los valores correctos del `POSTGRESQL_HOST` y `POSTGRESQL_PASSWORD` que no se comparten en este tutorial por temas de seguridad y cuyos valores reales se deben obtener de la instancia de Cloud SQL.

Luego ejecutamos el docker compose para levantar los contenedores de Rabbit y el API.

```bash
sudo docker compose up -d rabbitmq api 
```

Podemos confirmar que el API está corriendo revisando el ping del servidor

```bash
curl http://34.83.121.100/ping
```

## Paso 5: Configurando nuestro proyecto para el uso del NFS

Debido a la arquitectura de la migración en la nube de GCP es necesario modificar nuestro proyecto para poder tener una sola carpeta compartida, cuyos subdirectorios se puedan actualizar a medida que se ejecuta cada proceso del worker.

El proyecto inicialmente tenía una estructura de dos carpetas para los archivos de video: 
```bash
/MISW-4203-Backend-Cloud/videos-converted
/MISW-4203-Backend-Cloud/videos-uploaded
```
![[Pasted image 20240419195244.png]]

Ahora pasa a tener una sola carpeta raíz `shared`  que sera el directorio compartido por el NFS y cuyos subdirectorios serán los que se tenía anteriormente para el almacenamiento `videos-converted` y `videos-uploaded` quedando de la siguiente manera nuestro directorio del proyecto:
```bash
/MISW-4203-Backend-Cloud/shared/videos-converted
/MISW-4203-Backend-Cloud/shared/videos-uploaded
```

Nota: claramente se actualiza el código fuente de la aplicación para asegurarnos que funcione correctamente en los nuevos directorios

Después de realizar el tutorial [NFS](https://www.youtube.com/watch?v=Q4k-_WOoRt4) para montar el servidor de archivos, es importante asegurarse que los dos directorios de videos se hayan compartido desde el cliente hasta el servidor de archivos.

Cliente web-server:
![[Pasted image 20240419202319.png]]

Servidor file-server:
![[Pasted image 20240419202438.png]]


* Documento de escenarios y resultados de las pruebas de estrés
      * Página Wiki E1- Arquitectura de la Aplicación]()
      * E2-Arquitectura de la aplicación]()
* Documento de la arquitectura de la aplicación
      * Página Wiki E1- Arquitectura de la Aplicación]()
      * E2-Arquitectura de la aplicación]()

Otras actividades: 
* Aplicación desplegada y en ejecución sobre GCP.
* Documentación de la aplicación, con el conjunto de instrucciones necesarias para su ejecución
* Release del código fuente en el repositorio del grupo en GitHub
* Documentación en GitHub

### Documentación - Arquitectura de la Aplicación
"E2-Arquitectura de la aplicación", donde detallamos la arquitectura implementada, analizamos los resultados de las pruebas de estrés y discutimos las estrategias para escalar la aplicación. Este documento también aborda las limitaciones encontradas durante el desarrollo y despliegue.

### Detalles del Modelo de Despliegue en la Nube
- **Compute Engine**: Desplegamos instancias dedicadas para el servidor web, el worker y el almacenamiento NFS, seleccionando configuraciones de hardware que equilibran costo y rendimiento.
- **Cloud SQL**: Configuramos una base de datos en Cloud SQL, seleccionando un plan de desarrollo para minimizar los costos durante las fases iniciales y pruebas.

### Proceso de Implementación
1. **Configuración de Instancias**: Establecimos tres instancias de cómputo separadas para el servidor web, el worker y el almacenamiento de archivos (NFS), configurando cada una con las dependencias necesarias y optimizando las configuraciones de red y seguridad.
2. **Integración con Cloud SQL**: Modificamos la configuración de nuestro servidor web y worker para integrarse con la base de datos en Cloud SQL, garantizando una transición fluida de los datos transaccionales a la gestión en la nube.
3. **Validación de Funcionalidades**: Verificamos que la aplicación web cumpliera exhaustivamente con todos los requisitos funcionales estipulados, realizando pruebas de integración y aceptación.

### Análisis de Capacidad
Realizamos un análisis meticuloso de capacidad, empleando dos escenarios de prueba distintos para evaluar la robustez y escalabilidad de la aplicación en la nube. Documentamos estos análisis en el informe "E2-Análisis de capacidad".

### Conclusión
La aplicación se desempeña ahora de manera eficiente y confiable en la infraestructura de GCP, cumpliendo con todos los requisitos funcionales y operando dentro de los límites de costos previstos. La experiencia acumulada y los resultados obtenidos demuestran nuestra capacidad para diseñar, implementar y gestionar aplicaciones en entornos de nube, estableciendo un modelo sólido para futuras escalas y mejoras.
