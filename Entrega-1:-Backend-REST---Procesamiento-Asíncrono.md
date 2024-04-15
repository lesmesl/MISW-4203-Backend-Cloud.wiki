# Entrega 1: Backend REST + Procesamiento Asíncrono

## Backend REST + Procesamiento Asíncrono - Descripción de la Aplicación Web

La **International FPV Drone Racing League (IDRL)** es una organización líder dedicada a promover y avanzar en el emocionante deporte de las carreras de drones en Primera Persona (FPV) a nivel global. La tecnología FPV permite a los pilotos obtener visuales en tiempo real desde una cámara instalada en el dron, ofreciendo una experiencia de carrera inmersiva y emocionante como ninguna otra. Con un compromiso de fomentar el talento y la innovación dentro de la comunidad FPV, IDRL se enorgullece en anunciar el lanzamiento de una iniciativa innovadora: **FPV Enthusiast Tour - IDRL**.

El **FPV Enthusiast Tour - IDRL** es una serie de eventos que abarca ocho países de América Latina, diseñados para brindar a los pilotos aficionados de drones la oportunidad de mostrar sus habilidades y competir en un escenario internacional. En cada país, se seleccionarán 24 sujetos para participar en el tour de acuerdo con su desempeño en la etapa inicial del torneo.

A fin de facilitar el proceso de clasificación al FPV Enthusiast Tour - IDRL, la IDRL requiere el desarrollo de una plataforma web de vanguardia. Tal plataforma servirá como un portal centralizado donde los pilotos aficionados pueden cargar sus mejores videos de carreras de drones FPV, al mismo tiempo que le facilitará al público general votar por sus presentaciones favoritas. Los autores de los vídeos con el mayor número de votos asegurarán un lugar entre los 24 mejores pilotos que competirán para representar a su país en la etapa posterior.

## Objetivos del Proyecto General

- Crear una plataforma web fácil de usar para que los pilotos aficionados de drones exhiban sus videos de carreras FPV.
- Implementar un sistema de votación robusto para que los espectadores emitan sus votos por los videos que más los impresione.
- Seleccionar los 24 mejores pilotos de cada país participante basados en los resultados de la votación.
- Fomentar la participación y el compromiso dentro de la comunidad FPV en América Latina.
- Posicionar a IDRL como un líder en la escena internacional de carreras de drones FPV.

## Objetivos de la Entrega 1

- Desarrollar una aplicación web que involucre el uso de servidores web y procesos en batch.
- Diseñar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema.

## Funciones Clave

- **Registro de usuarios:** Los pilotos pueden crear cuentas para subir los videos y seguir su progreso.
- **Presentación de videos:** Los pilotos pueden cargar sus videos de carreras de drones FPV en la plataforma.
- **Ajuste de los videos:** Cada video debe ser recortado a una duración máxima de 20 segundos y tener una relación de aspecto de 16:9. Además, debe agregarse como frame inicial y final el logo de la International FPV Drone Racing League (IDRL).
- **Votación pública:** Los visitantes pueden ver y votar por sus videos favoritos, influenciando el proceso de selección.
- **Tabla de posiciones:** Una tabla de posiciones dinámica mantendrá los videos mejor clasificados basados en los votos del público.

_Nota: Dado que se debe evitar que el usuario se quede esperando a que sus videos sean procesados según las características mencionadas, la edición se efectúa a través de tareas asíncronas. Una vez culminado el procesamiento, el estado del archivo se modifica._

## Implementación del Backend REST

Se implementa el backend REST de la aplicación web para habilitar a los usuarios interesados en explorar la plataforma. Las actividades definidas incluyen el desarrollo de servicios REST para la creación de cuentas de usuario, inicio de sesión, listado de tareas de edición, subida y edición de vídeos, obtención de información de tareas específicas y borrado de videos.

### Actividades

- Desarrollar y exponer un servicio REST (POST) para crear una cuenta de usuario en la aplicación. [Ver código de la API](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/api.py)
- Desarrollar y exponer un servicio REST (POST) para iniciar sesión en la aplicación web. [Ver código de la API](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/api.py)
- Desarrollar y exponer un servicio REST (GET) para listar todas las tareas de edición que pertenecen a un usuario. [Ver código de la API](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/api.py)
- Desarrollar y exponer un servicio REST (POST) para subir y editar un vídeo. [Ver código de la API](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/api.py)
- Desarrollar y exponer un servicio REST (GET) para obtener la información de una tarea de edición específica. [Ver código de la API](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/api.py)
- Desarrollar y exponer un servicio REST (DELETE) para borrar el video original y el video editado de un usuario, si y solo si el estado del proceso indica que se halla disponible. [Ver código de la API](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/api.py)
- [Despliegue de la aplicación](https://github.com/lesmesl/MISW-4203-Backend-Cloud/tree/main)
- Documento de arquitectura de la aplicación: [**Página Wiki E1- Arquitectura de la Aplicación**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Arquitectura-de-la-Aplicaci%C3%B3n:--International-FPV-Drone-Racing-League-(IDRL)) y [**E1 - Arquitectura de la Aplicación.pdf**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/14972150/E1.-.Arquitectura.de.la.Aplicacion.pdf).
- Documento de Analisis de Capacidad: [**Pagina Wiki E1 - Plan de Análisis de Capacidad**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-An%C3%A1lisis-de-Capacidad) y [**E1 - Plan de Análisis de Capacidad.pdf**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/14971625/E1.-.Plan.de.Analisis.de.Capacidad.pdf)
- Colecciones, documentación y escenarios de pruebas en Postman:
  * [**Página WIKI Entrega 1: Documentación en Postman**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Documentaci%C3%B3n-en-Postman-de-la-API-REST)
  * [**Workspace de Colecciones Postman: IDRL API**](https://www.postman.com/speeding-sunset-217733/workspace/public-idrl-api-uniandes/collection/5831053-9e42e5ab-53d2-4fc6-9081-d4d3a481e191) 
  * [**Código de Colecciones Postman: IDRL API.postman_collection.json**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/IDRL%20API.postman_collection.json)
  * [**Código de Environment backend Cloud.postman_environment.json**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/Environment%20backend%20Cloud.postman_environment.json)
- [**Video de demostracion de Proyecto - API + Procesos asíncronos y Colecciones en Postman, Arquitectura y Análisis de Capacidad**](https://www.youtube.com/watch?v=IJIeDC9ll08)

##  Diseño de la Arquitectura
* **Arquitectura de la Aplicación**
    * [**Página Wiki E1- Arquitectura de la Aplicación**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Arquitectura-de-la-Aplicaci%C3%B3n:--International-FPV-Drone-Racing-League-(IDRL))
     * [**E1 - Arquitectura de la Aplicación.pdf**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/14972150/E1.-.Arquitectura.de.la.Aplicacion.pdf)

## Especificación del API REST

El código fuente completo de la aplicación está disponible en el siguiente [Enlace](https://github.com/lesmesl/MISW-4203-Backend-Cloud/tree/main). El archivo [**api.py**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/api.py) configura y ejecuta una aplicación Flask para gestionar operaciones relacionadas con usuarios, autenticación, y manejo de videos en la plataforma web de la International FPV Drone Racing League (IDRL). Utiliza PostgreSQL para el almacenamiento de datos, JWT para la autenticación, y RabbitMQ para la comunicación asíncrona de mensajes, optimizando así la interacción y el rendimiento del sistema.


### Configuración Inicial
- **Flask y SQLAlchemy**: Se inicia la aplicación Flask y se configura la conexión con PostgreSQL usando SQLAlchemy para gestionar las operaciones de base de datos.
- **CORS**: Se configura el soporte de CORS para permitir peticiones de cualquier origen.
- **JWT**: Se establece una clave secreta para el manejo de JSON Web Tokens, asegurando la autenticación en las rutas protegidas.
- **Logging**: Configuración de los logs para registrar actividades y errores.


### Modelos de Datos
- **User**: Modelo para gestionar los datos de los usuarios.
- **Video**: Modelo para almacenar información sobre los videos subidos.
- **Task**: Modelo para registrar tareas asociadas a los videos, como la edición o procesamiento.

Se crearon los siguientes endpoints para el API REST:

* `/api/auth/signup`: POST, para crear una cuenta de usuario.
* `/api/auth/login`: POST, para iniciar sesión y obtener un token de autorización.
* `/api/tasks`: GET, para listar todas las tareas de edición de un usuario autorizado.
* `/api/tasks`: POST, para subir un video y crear una nueva tarea de edición de video.
* `/api/tasks/int:task_id`: GET, para obtener la información de una tarea específica.
* `/api/tasks/int:task_id`: DELETE, para eliminar una tarea de edición específica.
* `/api/videos`: GET, para obtener todos los videos.
* `/api/videos/top`: GET, para listar los videos mejor valorados.
* `/api/videos/int:video_id/vote`: POST, para votar por un video.

Cada uno de estos endpoints está diseñado para facilitar la interacción con la plataforma IDRL, asegurando la gestión eficiente de usuarios, tareas de edición de video y la participación de la comunidad a través de votaciones.


## Procesamiento Asíncrono y Validación de Servicios

El aplicativo implementa procesos asíncronos para manejar operaciones intensivas, como la edición de videos. Utiliza **RabbitMQ** como broker de mensajes para gestionar estas tareas de forma no bloqueante, asegurando que la interfaz de usuario permanezca responsiva durante el procesamiento de video. Este esquema de procesamiento incluye los siguientes pasos para cada archivo en estado `uploaded` `(cargado)`:

- **Edición de Video**: Utiliza `ffmpeg` para adaptar el video a las especificaciones requeridas, realizando acciones como recortes, escalados y adición de marcas de agua.
- **Almacenamiento del Video Procesado**: Guarda el video convertido en un sistema de archivos sin eliminar el original y cambia su estado a `processed` `(procesado)`.
Estas funcionalidades son gestionadas desde la aplicación y se ejecutan de modo asíncrono para mejorar la eficiencia y el rendimiento del sistema. En esta primera iteración del producto, se centra en la robustez del procesamiento de video y la gestión de tareas. Consulte el siguiente [enlace](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Procesamiento-de-Videos) para saber mas del procesamiento de videos .

Para asegurar la calidad y la correcta integración de los servicios, se desarrolla un conjunto de pruebas con Postman:
  * **Documentación en Postman de la API REST**
    * [**Página WIKI Entrega 1: Documentación en Postman**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Documentaci%C3%B3n-en-Postman-de-la-API-REST)
    * [**Workspace de Colecciones Postman: IDRL API**](https://www.postman.com/speeding-sunset-217733/workspace/public-idrl-api-uniandes/collection/5831053-9e42e5ab-53d2-4fc6-9081-d4d3a481e191)
    * [**Código de Colecciones Postman: IDRL API.postman_collection.json**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/IDRL%20API.postman_collection.json)
    * [**Código de Environment backend Cloud.postman_environment.json**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/Environment%20backend%20Cloud.postman_environment.json)

## Seguridad

La plataforma utiliza JWT para la autenticación de usuarios, asegurando que todas las transacciones y el acceso a los recursos sensibles estén debidamente protegidos. Además, se implementan políticas de CORS para controlar el acceso de recursos a dominios externos, y se utiliza HTTPS para cifrar la comunicación entre el cliente y el servidor.

##  Análisis de Capacidad
* **Análisis de Capacidad**
     * [**Pagina Wiki E1 - Plan de Análisis de Capacidad**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-An%C3%A1lisis-de-Capacidad)
     * [**E1 - Plan de Análisis de Capacidad.pdf**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/14971625/E1.-.Plan.de.Analisis.de.Capacidad.pdf)

##  Sustentación de Aplicación 
* [**Video de sustentación de Proyecto - API + Procesos asíncronos y Colecciones en Postman, Arquitectura y Análisis de Capacidad**](https://www.youtube.com/watch?v=IJIeDC9ll08)