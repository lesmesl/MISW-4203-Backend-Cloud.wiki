# Documentación en Postman de la API REST para la Plataforma Web IDRL

Se desarrolla una API REST para la plataforma web de la International FPV Drone Racing League (IDRL). Esta API permite a los usuarios interactuar con la plataforma, incluyendo la carga de videos, tareas de procesamiento de videos y la visualización de los videos mejor valorados. Se ha estructurado de acuerdo con las especificaciones del esquema Postman y está diseñada para interactuar con un backend definido en la dirección base `http://localhost:5050`. 

## Configuración de Postman

Para comenzar, es necesario importar la [**Colección de Postman: IDRL API.postman_collection.json**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/IDRL%20API.postman_collection.json) proporcionada, que contiene las definiciones y ejemplos de los endpoints de la API y el archivo de [**Environment**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/Environment%20backend%20Cloud.postman_environment.json). Puedes hacerlo descargando el archivo JSON de la colección y luego importándolo en Postman.

Consulte el [**Workspace de Colecciones Postman: IDRL API**](https://www.postman.com/speeding-sunset-217733/workspace/public-idrl-api-uniandes/collection/5831053-9e42e5ab-53d2-4fc6-9081-d4d3a481e191)

## Endpoints de la API

### Crear Usuario
* **Crear Usuario**: Permite la creación de un nuevo usuario enviando sus datos personales y credenciales a través de una petición POST. La respuesta exitosa devuelve un mensaje de confirmación y los datos del usuario creado.
- **Método**: POST
- **URL**: `{{base_url}}/api/auth/signup`
- **Cuerpo de la solicitud**:
  ```json
  {
    "name": "anderson",
    "email": "anderson@gmail.com",
    "user": "anderson",
    "password": "anderson"
  }

### Iniciar Sesión
* **Iniciar Sesión**: Este endpoint autentica a los usuarios mediante sus credenciales. Si la autenticación es exitosa, se devuelve un token JWT que se almacena en una variable de entorno para su uso en sesiones subsiguientes.
- **Método**: POST
- **URL**: `{{base_url}}/api/auth/login`
- **Cuerpo de la solicitud**:
  ```json
  {
    "user": "anderson",
    "password": "anderson"
  }

- Nota: Al iniciar sesión, se debe capturar el token de la respuesta y asignarlo a una variable de entorno en Postman para su uso en las solicitudes autenticadas.

### Crear Tarea de Edición
* **Crear Tarea de Edición**: Permite a los usuarios autenticados subir videos para su edición, enviando un archivo de video a través de una petición POST. La respuesta incluye un mensaje de éxito al crear la tarea.
- **Método**: POST
- **URL**: `{{base_url}}/api/tasks`
- **Autenticación**: Bearer Token (usar el token obtenido al iniciar sesión)
- **Cuerpo de la solicitud**: Formato multipart/form-data con un campo de tipo file para cargar el videom, seleccione el video a cargar que se encuentran dentro del repositorio.

### Obtener Tareas de Edición
* **Obtener Tareas de Edición**: Recupera la lista de tareas de edición de video para el usuario autenticado, devolviendo detalles como el ID, estado y nombre del archivo de video.
- **Método**: GET
- **URL**: `{{base_url}}/api/tasks`

### Obtener Videos Mejor Valorados
* **Obtener Videos Mejor Valorados**: Extrae una lista de videos que han sido mejor valorados por los usuarios, ordenados por su calificación.
- **Método**: GET
- **URL**: `{{base_url}}/api/videos/top`

### Obtener Todos los Videos
* **Obtener Todos los Videos**: Devuelve todos los videos disponibles, con detalles como ID, nombre, ruta de acceso y valoración.
- **Método**: GET
- **URL**: `{{base_url}}/api/videos`

### Votar Video
* **Votar Video**: Permite a los usuarios autenticados votar por un video específico, enviando su ID y actualizando su calificación en el sistema.
- **Método**: POST
- **URL**: `{{base_url}}/api/videos/:id/vote`
- **Parámetros de URL**: `id` - ID del video a votar.
- **Autenticación**: Bearer Token (usar el token obtenido al iniciar sesión)

### Obtener Información de una Tarea
* **Obtener Información de una Tarea**: Recupera los detalles de una tarea de edición específica por su ID, incluyendo estado y URL del video.
- **Método**: GET
- **URL**: `{{base_url}}/api/tasks/:id`
- **Parámetros de URL**: id - ID de la tarea específica.

### Eliminar Tarea
* **Eliminar Tarea**: Permite a los usuarios autenticados eliminar una tarea de edición específica, enviando su ID a través de una petición DELETE. La respuesta confirma la eliminación exitosa de la tarea.
- **Método**: DELETE
- **URL**: `{{base_url}}/api/tasks/:id`
- **Parámetros de URL**: id - ID de la tarea a eliminar.


### Uso de Variables de Entorno
Para facilitar el uso de la API en Postman, se recomienda utilizar variables de [**entorno**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/Environment%20backend%20Cloud.postman_environment.json) para almacenar valores como la URL base de la API y el token de autenticación. Esto permite reutilizar las mismas solicitudes para diferentes entornos de desarrollo, pruebas y producción.

El entorno [**Environment backend Cloud**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/Environment%20backend%20Cloud.postman_environment.json)contiene las variables clave para la configuración y operación de las llamadas API:
- **base_url**: Define la URL base del backend `http://localhost:5050`.
- **token**: Almacena el token de autenticación JWT para ser utilizado en las peticiones que requieren autenticación.

### Pruebas y Validaciones
- [**Workspace de Colecciones Postman: IDRL API**](https://www.postman.com/speeding-sunset-217733/workspace/public-idrl-api-uniandes/collection/5831053-9e42e5ab-53d2-4fc6-9081-d4d3a481e191)
- **[Link en Postman Actualizado](https://www.postman.com/speeding-sunset-217733/workspace/public-idrl-api-uniandes/request/5831053-6dffd3de-621a-4b7d-8412-abee0b6061e2)**
- [**Script de Colecciones Postman: IDRL API.postman_collection.json**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/IDRL%20API.postman_collection.json)
- [**Script de Environment backend Cloud.postman_environment.json**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/Environment%20backend%20Cloud.postman_environment.json)
- [**Video de demostracion de Proyecto - API y Colecciones en Postman, Documentos y Repositorio**](https://www.youtube.com/watch?v=IJIeDC9ll08)