# Documentación en Postman de la API REST para la Plataforma Web IDRL

Se desarrolla una API REST para la plataforma web de la International FPV Drone Racing League (IDRL). Esta API permite a los usuarios interactuar con la plataforma, incluyendo la carga de videos, la votación y la visualización de los videos mejor valorados. 

## Configuración de Postman

Para comenzar, es necesario importar la colección de Postman proporcionada, que contiene las definiciones y ejemplos de los endpoints de la API. Puedes hacerlo descargando el archivo JSON de la colección y luego importándolo en Postman.

## Endpoints de la API

### Crear Usuario

- **Método**: POST
- **URL**: `{{base_url}}/users`
- **Cuerpo de la solicitud**:
  ```json
  {
    "name": "anderson",
    "email": "anderson@gmail.com",
    "user": "anderson",
    "password": "anderson"
  }

### Iniciar Sesión

- **Método**: POST
- **URL**: `{{base_url}}/login`
- **Cuerpo de la solicitud**:
  ```json
  {
    "user": "anderson",
    "password": "anderson"
  }

- Nota: Al iniciar sesión, se debe capturar el token de la respuesta y asignarlo a una variable de entorno en Postman para su uso en las solicitudes autenticadas.

### Subir Video
- **Método**: POST
- **URL**: `{{base_url}}/video`
- **Autenticación**: Bearer Token (usar el token obtenido al iniciar sesión)
- **Cuerpo de la solicitud**: Formato multipart/form-data con un campo de tipo file para el video.

### Obtener Videos

- **Método**: GET
- **URL**: `{{base_url}}/videos`


### Obtener Videos Mejor Valorados

- **Método**: GET
- **URL**: `{{base_url}}/videos/top`


### Votar Video
- **Método**: POST
- **URL**: `{{base_url}}/videos/:id/vote`
- **Parámetros de URL**: id - ID del video a votar.
- **Autenticación**: Bearer Token (usar el token obtenido al iniciar sesión)

### Uso de Variables de Entorno
Para facilitar el uso de la API en Postman, se recomienda utilizar variables de entorno para almacenar valores como la URL base de la API y el token de autenticación. Esto permite reutilizar las mismas solicitudes para diferentes entornos de desarrollo, pruebas y producción.

### Pruebas y Validaciones

- [**Script de Pruebas Colecciones Postman **](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/Flask%20API%20Collection.postman_collection.json)
