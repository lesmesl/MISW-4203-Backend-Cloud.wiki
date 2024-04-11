# Informe de Procesamiento de Videos con Docker y FFmpeg

## Visión General

Como parte del desarrollo para la International FPV Drone Racing League (IDRL), implementamos un proceso automatizado de edición de videos. Este proceso asegura que cada video cumpla con los requisitos específicos de la plataforma: una duración máxima de 20 segundos, una relación de aspecto de 16:9 y la inclusión del logo de la IDRL al inicio y final de cada video.

## Construcción del Entorno con Dockerfile

Utilizamos un `Dockerfile` para crear un entorno controlado que incluye Ubuntu 18.04 y FFmpeg, una herramienta de línea de comandos crucial para la edición de video.

- **Imagen Base**: Seleccionamos `ubuntu:18.04` por su estabilidad y compatibilidad.
- **Dependencias**: Instalamos FFmpeg para manipular y procesar archivos de video.
- **Directorio de Trabajo**: Establecemos `/scripts` como el directorio de trabajo en nuestro contenedor de Docker.

## Orquestación con Docker Compose

En `docker-compose.yml`, definimos la configuración necesaria para construir y correr nuestro contenedor que se encarga del procesamiento de videos:

- **Servicio**: Nuestro servicio `ffmpeg-container` se construye según el contexto proporcionado en el `Dockerfile`.
- **Volúmenes**: Configuramos un volumen que sincroniza un directorio local con el directorio en el contenedor para acceder a los scripts y videos necesarios.
- **Comando**: Iniciamos el contenedor ejecutando `procesar_videos.sh` a través de bash.

## Automatización con Bash: `procesar_videos.sh`

El script `procesar_videos.sh` maneja la automatización:

1. Comprobamos la disponibilidad de FFmpeg.
2. Especificamos las rutas para el logo y los directorios de los videos originales y procesados.
3. Creamos el directorio de salida para los videos procesados, si no existe previamente.
4. Procesamos los videos, incorporando el logo y ajustando el formato según nuestras especificaciones.
5. Almacenamos los videos procesados en la ubicación designada.

### Edición con FFmpeg

La instrucción de FFmpeg incluida en el script ejecuta las siguientes operaciones:

- Incorpora el logo de la IDRL a los videos.
- Recorta la duración de los videos a 20 segundos.
- Ajusta la resolución a 360p y modifica las dimensiones para cumplir con la relación de aspecto de 16:9, preservando la calidad visual en un formato estándar.

## Procedimiento de Ejecución

El proceso se inicia con `docker-compose up --build`, lo que lleva a la construcción de la imagen de Docker y la ejecución del contenedor. Dentro del contenedor, se ejecuta `procesar_videos.sh`, procesando los videos en masa y generando las versiones finales en el directorio de salida.

## Comandos para la Ejecución

Para iniciar el proceso, ejecutamos:

```bash
docker-compose up --build
```

Este comando construye la imagen de Docker y arranca el contenedor, que posteriormente procesa los videos de acuerdo con el script procesar_videos.sh.
