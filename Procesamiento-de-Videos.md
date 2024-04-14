# Informe de Procesamiento de Videos con Docker y FFmpeg

## Visión General

Como parte del desarrollo para la International FPV Drone Racing League (IDRL), implementamos un proceso automatizado de edición de videos. Este proceso asegura que cada video cumpla con los requisitos específicos de la plataforma: una duración máxima de 20 segundos, una relación de aspecto de 16:9 y la inclusión del logo de la IDRL al inicio y final de cada video.

## 1. Procedimiento de Carga de Vídeo

Usuarios autenticados inician la carga de vídeos a través del endpoint `/api/tasks`, donde se valida la extensión del archivo y se almacena en el servidor. Cada vídeo se registra en la base de datos en la entidad `Video`, y simultáneamente, se crea una instancia de `Task` con estado "uploaded".

## 2. Publicación de Mensajes en RabbitMQ

Posterior al almacenamiento del vídeo, se publica un mensaje en RabbitMQ conteniendo información crucial como nombre del archivo, ruta, ID del usuario, y ID de la tarea, facilitando el procesamiento futuro del vídeo.

## 3. Consumo y Procesamiento del Vídeo

Un consumidor en RabbitMQ espera mensajes, activando el procesamiento de vídeos al recibir uno. El procesamiento incluye:

- **Validación de Audio**: Se verifica la presencia de audio.
- **Operaciones con ffmpeg**:
  - Transformación de imágenes en vídeo.
  - Recorte del vídeo a 20 segundos.
  - Escalado a resolución.
  - Combinación de segmentos de logo IDRL al inicio y final.
- **Verificación de Procesamiento**: Se confirma la existencia del archivo editado y se actualiza el estado de la tarea  "completado" según el resultado del procesamiento. En caso de error durante el procesamiento, se registra y actualiza el estado de la tarea acorde a la naturaleza del problema.

## 4. Gestión de Tareas y Vídeos

La aplicación provee funcionalidades para la gestión de tareas y vídeos a través de rutas RESTful que permiten listar, visualizar, editar y eliminar tareas y vídeos.

## 5. Autenticación de Usuarios

Se implementa seguridad mediante tokens JWT para asegurar que solo usuarios autenticados puedan acceder a las funcionalidades de la aplicación, manteniendo la integridad y seguridad de las operaciones.

