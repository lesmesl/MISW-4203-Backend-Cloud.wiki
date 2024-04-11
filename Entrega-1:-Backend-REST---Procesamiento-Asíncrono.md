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

_Nota: Dado que se debe evitar que el usuario se quede esperando a que sus videos sean procesados según las características mencionadas, la edición se efectúa a través de tareas asíncronas o en batch. Una vez culminado el procesamiento, el estado del archivo se modifica._

## Implementación del Backend REST

Se implementa el backend REST de la aplicación web para habilitar a los usuarios interesados en explorar la plataforma. Las actividades definidas incluyen el desarrollo de servicios REST para la creación de cuentas de usuario, inicio de sesión, listado de tareas de edición, subida y edición de vídeos, obtención de información de tareas específicas y borrado de videos.

### Actividades

- Desarrollar y exponer un servicio REST (POST) para crear una cuenta de usuario en la aplicación.
- Desarrollar y exponer un servicio REST (POST) para iniciar sesión en la aplicación web.
- Desarrollar y exponer un servicio REST (GET) para listar todas las tareas de edición que pertenecen a un usuario.
- Desarrollar y exponer un servicio REST (POST) para subir y editar un vídeo.
- Desarrollar y exponer un servicio REST (GET) para obtener la información de una tarea de edición específica.
- Desarrollar y exponer un servicio REST (DELETE) para borrar el video original y el video editado de un usuario, si y solo si el estado del proceso indica que se halla disponible.
- Despliegue de la aplicación (Docker o Máquina Virtual).
- Documento de arquitectura de la aplicación: **E1-Arquitectura de la Aplicación**.
- Colecciones, documentación y escenarios de pruebas en Postman: **E1-Plan de Análisis de Capacidad**.

## Especificación del API REST

Se crearon los siguientes endpoints para el API REST:

- **/api/auth/signup:** POST, para crear una cuenta de usuario.
- **/api/auth/login:** POST, para iniciar sesión y obtener un token de autorización.
- **/api/tasks:** GET, para listar todas las tareas de edición de un usuario autorizado.
- **/api/tasks:** POST, para crear una nueva tarea de edición de video.
- **/api/tasks/<int:id_task>:** GET, para obtener la información de una tarea específica y descargar el video procesado.
- **/api/tasks/<int:id_task>:** DELETE, para borrar el video original y el video editado de un usuario, si y solo si el estado del proceso indica que se halla disponible.

Cada endpoint requiere parámetros específicos y, en algunos casos, un token de autorización para garantizar la seguridad y la autenticidad de las solicitudes. Los detalles de implementación y los parámetros requeridos se definen en la documentación técnica asociada a la API REST.

## Procesamiento Asíncrono y Validación de Servicios

El aplicativo ejecuta un proceso asíncrono, ya sea a través de un cron a nivel de sistema operativo o mediante un administrador de colas de mensajes como Celery y un Broker de mensajería como Kafka. Este proceso se encarga de consultar en la base de datos todos los archivos en el estado `uploaded` (cargado). Para cada uno de estos archivos, el sistema realiza las siguientes acciones:

- Edita el video para adaptarlo a las especificaciones definidas en los requerimientos de la aplicación.
- Guarda el video convertido (sin borrar el original) en un sistema de archivos y cambia su estado a `processed` (procesado).

Estas funcionalidades se ofrecen desde una única aplicación web y se ejecutan de modo asíncrono. Dado que esta es la primera iteración del producto, no se exigen otras funcionalidades relacionadas con el aplicativo.

Para validar los servicios, se diseña un conjunto de escenarios de prueba automatizados con Postman. Postman proporciona diversas utilidades, incluida la documentación de los endpoints de un API REST. Se crea un workspace para el equipo de trabajo del proyecto, donde colaboran para crear una colección de endpoints, delimitando los parámetros mínimos para emplear adecuadamente el API. Se documenta cada una de las rutas, generando su respectivo escenario de ejemplo, y se publica el resultado. La URL de la documentación se anexa al informe de arquitectura de la aplicación.

## [Análisis de Capacidad](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-An%C3%A1lisis-de-Capacidad)

Se realiza un análisis de capacidad para conocer la especificación del análisis que debe realizar a la aplicación consulte: 
- [**Documento E1: Plan de análisis de capacidad:**]()
- [**Pagina de Wiki E1-Plan de Análisis de Capacidad**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-An%C3%A1lisis-de-Capacidad)