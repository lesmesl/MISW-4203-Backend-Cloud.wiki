# Entrega 5: Arquitectura de la Aplicación: International FPV Drone Racing League (IDRL)

## Objetivo
El objetivo de esta entrega es describir la arquitectura refinada de la aplicación IDRL, las conclusiones derivadas de las pruebas de estrés ejecutadas, y las consideraciones adicionales para continuar escalando la aplicación web y así atender a los cientos de usuarios finales que van a subir archivos o consumir recursos del API REST de manera concurrente.


## Descripción 
En esta entrega, hemos migrado la aplicación web de la International FPV Drone Racing League (IDRL) a una plataforma PaaS utilizando Google Cloud Run. Se han realizado configuraciones y despliegues en diferentes servicios de Google Cloud Platform (GCP) para asegurar el correcto funcionamiento y escalabilidad de la aplicación.


## Información del Equipo de Desarrollo

| **Proyecto**        | International FPV Drone Racing League (IDRL)   |                     |
|-----------------|---------------------|---------------------|
| **Grupo**       |       Grupo 16      |                     |
| **Integrantes** | **Nombre**          | **Rol**             |
|                 | Anderson Rodriguez  | Desarrollador        |
|                 | Pedro Buitrago | Desarrollador |
|                 | Irina Sinning  | Desarrollador  |
|                 | Camilo Lesmes  | Desarrollador |

## Contexto del Problema
El proyecto busca desarrollar una plataforma para la presentación y votación de videos de carreras de drones FPV, con el objetivo de seleccionar a los mejores pilotos basados en los votos de los espectadores y fomentar la participación de la comunidad FPV en América Latina.

- [Wiki del Proyecto](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki)
- [Readme](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/README.md)

## Requerimientos
###  **Objetivos de Negocio:**
  - Crear una plataforma fácil de usar para la presentación de videos de carreras de drones.
  - Implementar un sistema de votación para que los espectadores puedan votar por sus videos favoritos.
  - Seleccionar los 24 mejores pilotos de cada país participante basado en los resultados de la votación.
  - Fomentar la participación y el compromiso dentro de la comunidad FPV en América Latina.
  - Posicionar a IDRL como un líder en la escena internacional de carreras de drones FPV.


### **Funciones Técnicas Clave:**
- **Registro de usuarios:** Los pilotos pueden crear cuentas para subir los videos y seguir su progreso.
- **Presentación de videos:** Los pilotos pueden cargar sus videos de carreras de drones FPV en la plataforma.
- **Ajuste de los videos:** Cada video debe ser recortado a una duración máxima de 20 segundos y tener una relación de aspecto de 16:9. Además, debe agregarse como frame inicial y final el logo de la International FPV Drone Racing League (IDRL).
- **Votación pública:** Los visitantes pueden ver y votar por sus videos favoritos, influenciando el proceso de selección.
- **Tabla de posiciones:** Una tabla de posiciones dinámica mantendrá los videos mejor clasificados basados en los votos del público.

_Nota: Dado que se debe evitar que el usuario se quede esperando a que sus videos sean procesados según las características mencionadas, la edición se efectúa a través de tareas asíncronas o en batch. Una vez culminado el procesamiento, el estado del archivo se modifica._

## Arquitectura de la Solución

#### [**Diseño de la Arquitectura Semana 1-2 - Entrega 1**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Arquitectura-de-la-Aplicaci%C3%B3n:--International-FPV-Drone-Racing-League-(IDRL))
   * [**Página Wiki E1- Arquitectura de la Aplicación Semana 1-2**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Arquitectura-de-la-Aplicaci%C3%B3n:--International-FPV-Drone-Racing-League-(IDRL))
   * [Vista Funcional - Semana 1-2](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/78b516c6-ab82-43e4-9a8e-67de17aa9970)
   * [Vista Despliegue - Semana 1-2](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/10b0403e-305b-4727-9343-b86ad3803150)

#### [**Arquitectura Semana 3 - Entrega 2**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-2:-Arquitectura-de-la-Aplicaci%C3%B3n)
  * [**Página Wiki E2- Arquitectura de la Aplicación Semana 1-2**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-2:-Arquitectura-de-la-Aplicaci%C3%B3n)
  * [Video Explicativo Semana 3](https://www.loom.com/share/450b37fd483f436c989ddeb7b741f849?sid=e89b60f6-928b-4302-a11d-c4e66d307e0a)
  * [Vista Despliegue - Semana 3](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/e200ac77-9e2d-49af-9200-65c706690ae0)


#### [**Arquitectura Semana 4-5  - Entrega 3**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-3:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))  
 * [**Pagina de la Wiki - Entrega 3: Arquitectura de la Aplicación**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-3:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))
 * [**Diagrama de Despliegue Semana 4-5**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/bd5246d2-f991-4546-9297-78ad6d2e12aa)
 * [**Video Entrega 3 - Arquitectura de la Aplicación**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EWjA7jGgEo5JkeWVB-r--5IBsmiTgNZ1CCwof8_22-d5sA?e=OHEwlj)

####  [**Arquitectura Semana 6  - Entrega 4**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-4:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL)) 
 * [**Pagina de la Wiki - Entrega 4: Arquitectura de la Aplicación**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-4:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))
 * [**Diagrama de Despliegue Semana 6 - Link Imagen**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/245f2c6c-3bb5-4149-be82-ed8de4cdbe6f)



### [**Arquitectura Semana 7-8  - Entrega 5**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-5:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL)) 
* [**Página Wiki Entrega 5- Arquitectura de la Aplicación**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-5:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))
  * [**Diagrama de Despliegue - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública - Link Imagen**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/e0a7eed8-2cba-41ba-a07f-763dbcec9874)
  * ![**Diagrama de Despliegue - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/e0a7eed8-2cba-41ba-a07f-763dbcec9874)
* En la arquitectura de la aplicación API IDRL, desplegada en Google Cloud Platform, utilizamos varios componentes clave para asegurar una operación eficiente y escalable. Los usuarios acceden a la aplicación a través de internet, interactuando con la API desplegada en Google Cloud Run, la cual se gestiona mediante contenedores Docker alojados en Docker Hub. La API maneja las solicitudes de los usuarios y se comunica con una base de datos relacional Cloud SQL/PostgreSQL para almacenar y recuperar datos. Los videos subidos por los usuarios se almacenan en Cloud Storage, asegurando un almacenamiento escalable y de alta disponibilidad. Además, utilizamos Cloud Pub/Sub para la comunicación asíncrona entre la API y los workers, permitiendo un procesamiento eficiente de los videos en segundo plano. Los logs generados por la API y los workers se centralizan para facilitar el monitoreo y la resolución de problemas. Esta configuración nos permite escalar automáticamente según la demanda, mantener altos niveles de rendimiento y ofrecer una experiencia de usuario fluida y eficiente.
  
* [**Video Entrega 5 - Arquitectura de la Aplicación**](https://uniandes-my.sharepoint.com/:v:/g/personal/c_lesmesl_uniandes_edu_co/EXlqqxFtbHRCsMGZdqPWSo4BJfmf5ziyFSFOAn-srFxeZw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=IXzSf8)


### Cambios y Mejoras Implementadas

1. **Optimización del Dockerfile**:
    - Se optimizó el Dockerfile de la aplicación para reducir el tamaño de la imagen y mejorar los tiempos de despliegue.

2. **Configuración de Autoscaling**:
    - Se configuró el autoscaling en Google Cloud Run para ajustar automáticamente el número de instancias en función de la carga, asegurando un rendimiento óptimo en momentos de alta demanda.

3. **Mejora en la Gestión de Mensajes con Cloud Pub/Sub**:
    - Se implementaron mejoras en la configuración de Cloud Pub/Sub para manejar de manera eficiente la comunicación asíncrona entre la API y los workers, reduciendo el tiempo de espera para el procesamiento de videos.

4. **Ajustes en la Base de Datos Cloud SQL**:
    - Se realizaron ajustes en la configuración de la base de datos Cloud SQL, incluyendo la optimización de índices y la mejora de la concurrencia de acceso, para soportar un mayor número de lecturas concurrentes.

5. **Implementación de Caché**:
    - Se implementó un sistema de caché para almacenar temporalmente los resultados de consultas frecuentes, reduciendo la carga en la base de datos y mejorando los tiempos de respuesta de la API.

6. **Monitorización y Alertas Mejoradas**:
    - Se configuró Cloud Monitoring para un monitoreo más detallado de los recursos y servicios utilizados, y se establecieron alertas para detectar y responder rápidamente a posibles problemas de rendimiento.

7. **Optimización del Procesamiento de Videos**:
    - Se mejoró el algoritmo de procesamiento de videos para reducir el tiempo de edición y asegurar que todos los videos cumplan con los requisitos de duración y formato especificados.

8. **Refactorización del Código**:
    - Se realizó una refactorización del código para mejorar la mantenibilidad y escalabilidad de la aplicación, eliminando código redundante y aplicando mejores prácticas de desarrollo.

9. **Pruebas de Estrés y Documentación**:
    - Se ejecutaron pruebas de estrés exhaustivas para evaluar el rendimiento bajo condiciones de alta carga y se documentaron los resultados y las estrategias de mitigación implementadas.

10. **Mejoras en la Seguridad**:
    - Se implementaron mejoras en la gestión de credenciales y se utilizaron variables de entorno para manejar configuraciones sensibles, asegurando que las credenciales no se expongan en el código fuente.

11. **Integración con Docker Hub**:
    - Se configuró la integración con Docker Hub para almacenar y gestionar las imágenes Docker de la aplicación, facilitando el despliegue continuo y la gestión de versiones.

12. **Uso de Cloud Storage**:
    - Se utilizó Google Cloud Storage para almacenar los videos originales y procesados, asegurando un almacenamiento escalable y de alta disponibilidad.

13. **Despliegue en Google Cloud Run**:
    - La aplicación API y los workers fueron desplegados en Google Cloud Run, lo que permite una ejecución escalable y gestionada de contenedores sin la necesidad de administrar servidores.

14. **Uso de Logs Centralizados**:
    - Se implementó un sistema de logs centralizados para monitorear y analizar el comportamiento de la aplicación y los workers, facilitando la detección y resolución de problemas.

##  Desarrollo e Implementación

**Modelo de Despliegue - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública**
  * **Actividades requeridas para Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública**
    * [**Pagina de la wiki Entrega 5: Despliegue en PaaS ‐ Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-5:-Despliegue-en-PaaS-%E2%80%90-Migraci%C3%B3n-de-una-Aplicaci%C3%B3n-Web-a-una-Plataforma-PaaS-en-la-Nube-P%C3%BAblica)
    * [**Release API Entrega 5**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/releases/tag/v5.0) 
    * [**Workspace de Colecciones Postman: IDRL API**](https://www.postman.com/speeding-sunset-217733/workspace/public-idrl-api-uniandes/collection/5831053-9e42e5ab-53d2-4fc6-9081-d4d3a481e191)
    * [**Documento PDF Manual Despliegue - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública Entrega 5**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/15444574/Manual.de.despliegue.semana.8.pdf) 
    * [**Video Entrega 5 - Sustentación - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública - Parte 1**](https://uniandes-my.sharepoint.com/:v:/g/personal/c_lesmesl_uniandes_edu_co/EXlqqxFtbHRCsMGZdqPWSo4BJfmf5ziyFSFOAn-srFxeZw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=IXzSf8)
    * [**Video Entrega 5 - Sustentación - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública - Parte 2**](https://uniandes-my.sharepoint.com/:v:/g/personal/c_lesmesl_uniandes_edu_co/EXlqqxFtbHRCsMGZdqPWSo4BJfmf5ziyFSFOAn-srFxeZw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=IXzSf8)

## Pruebas de Carga y Escalabilidad
* **Análisis de Capacidad**
  * [**Pagina de la Wiki de Documentación - E5: Analisis de Capacidad**]()


## Conclusiones derivadas de las pruebas de estrés ejecutadas

Durante las pruebas de estrés realizadas a la aplicación desplegada en Google Cloud Run, se observaron varios puntos críticos y áreas de mejora:

1. **Capacidad de Escalabilidad**:
   - Google Cloud Run manejó eficientemente las solicitudes concurrentes, escalando automáticamente las instancias según la demanda. Sin embargo, se identificaron tiempos de respuesta más lentos durante los picos de carga máxima, lo que indica la necesidad de ajustar los parámetros de autoscaling para mejorar la capacidad de respuesta.

2. **Procesamiento de Videos**:
   - El procesamiento de videos en los workers mostró un desempeño adecuado bajo carga moderada. En condiciones de alta carga, se observaron retrasos en el procesamiento, sugiriendo la necesidad de optimizar el algoritmo de procesamiento y considerar la implementación de más workers para distribuir la carga.

3. **Gestión de Mensajes**:
   - Cloud Pub/Sub demostró ser una solución efectiva para la comunicación asíncrona entre la API y los workers. No obstante, se notaron retrasos en la entrega de mensajes bajo cargas extremadamente altas, lo que sugiere la necesidad de revisar y ajustar la configuración de Pub/Sub.

4. **Base de Datos**:
   - Cloud SQL manejó eficientemente múltiples accesos concurrentes a la base de datos. Sin embargo, durante las pruebas de carga máxima, se observó una degradación del rendimiento, indicando la necesidad de optimizar las consultas y considerar el uso de índices adicionales.

5. **Monitoreo y Alertas**:
   - Cloud Monitoring proporcionó una visibilidad clara del rendimiento de la aplicación. Las alertas configuradas funcionaron correctamente, permitiendo la identificación rápida de problemas de rendimiento.

## Consideraciones adicionales para continuar escalando la aplicación

1. **Mejora del Autoscaling**:
   - Ajustar los parámetros de autoscaling para responder más rápidamente a los aumentos de carga. Esto incluye configurar políticas de escalamiento más agresivas y asegurarse de que las instancias adicionales se inicien rápidamente.

2. **Optimización del Procesamiento de Videos**:
   - Mejorar el algoritmo de procesamiento para reducir el tiempo necesario para editar y preparar los videos. Considerar el uso de técnicas de procesamiento en paralelo para manejar múltiples videos simultáneamente.

3. **Ajustes en Cloud Pub/Sub**:
   - Revisar la configuración de Cloud Pub/Sub para mejorar la eficiencia en la entrega de mensajes bajo carga alta. Esto puede incluir aumentar el número de suscriptores y ajustar las políticas de entrega.

4. **Optimización de Consultas SQL**:
   - Realizar una auditoría de las consultas SQL utilizadas en la aplicación para identificar y optimizar las consultas más lentas. Considerar la implementación de índices adicionales y técnicas de particionamiento de la base de datos.

5. **Implementación de Caching**:
   - Implementar sistemas de caché para almacenar resultados de consultas frecuentes y reducir la carga en la base de datos. Esto mejorará los tiempos de respuesta y la eficiencia general de la aplicación.

6. **Monitoreo Continuo**:
   - Continuar monitoreando el rendimiento de la aplicación con Cloud Monitoring y ajustar las alertas y políticas de escalamiento según sea necesario para mantener un rendimiento óptimo.

## Modificaciones de las características de los recursos empleados

1. **Ajustes en Cloud SQL**:
   - Se optimizó la configuración de Cloud SQL para mejorar el rendimiento, incluyendo la implementación de índices y ajustes en las políticas de caché de consultas.

2. **Configuración de Cloud Storage**:
   - Se configuró Cloud Storage para manejar eficientemente el almacenamiento de videos, asegurando un acceso rápido y una alta disponibilidad.

3. **Mejora en la Gestión de Mensajes**:
   - Se realizaron ajustes en Cloud Pub/Sub para mejorar la entrega de mensajes y la eficiencia de la comunicación asíncrona.

4. **Optimización de Docker**:
   - Se optimizó el Dockerfile para reducir el tamaño de la imagen y mejorar los tiempos de despliegue. Además, se configuró la integración con Docker Hub para facilitar la gestión de versiones.

### Características de los Recursos Empleados

1. **Google Cloud Run**:
   - Servicio de ejecución de contenedores totalmente gestionado que permite una escalabilidad automática y eficiente de las instancias de la aplicación.

2. **Cloud SQL**:
   - Base de datos relacional gestionada, utilizada para almacenar los datos de la aplicación y asegurar el acceso concurrente eficiente.

3. **Cloud Storage**:
   - Servicio de almacenamiento de objetos, utilizado para almacenar videos originales y procesados de manera escalable y de alta disponibilidad.

4. **Cloud Pub/Sub**:
   - Sistema de mensajería asíncrona que facilita la comunicación entre la API y los workers, asegurando una entrega de mensajes rápida y confiable.

5. **Cloud Monitoring**:
   - Servicio de monitoreo y alertas utilizado para supervisar el rendimiento de la aplicación y detectar problemas de manera proactiva.

## Limitaciones del desarrollo realizado

1. **Capacidad de Procesamiento en Tiempo Real**:
   - Aún existen limitaciones en la capacidad de procesamiento en tiempo real de videos, especialmente bajo cargas extremas. Se requiere una mayor optimización del algoritmo de procesamiento y la implementación de más workers.

2. **Optimización de Consultas SQL**:
   - Aunque se realizaron mejoras en la base de datos, algunas consultas aún presentan tiempos de respuesta lentos bajo cargas altas. Se necesita una optimización continua y la implementación de índices adicionales.

3. **Entrega de Mensajes en Cloud Pub/Sub**:
   - Se observan retrasos en la entrega de mensajes bajo cargas muy altas. Se requiere una revisión continua y ajustes en la configuración de Pub/Sub para mejorar la eficiencia.

4. **Costos Asociados a Cloud SQL**:
   - El uso de Cloud SQL puede generar costos elevados. Es necesario monitorear y optimizar el uso de la base de datos para minimizar los gastos.

5. **Escalabilidad Automática**:
   - Aunque se configuró el autoscaling, la respuesta a los picos de carga podría mejorarse. Es necesario ajustar las políticas de escalamiento para asegurar una respuesta más rápida y eficiente.

Estas limitaciones indican áreas clave de enfoque para futuras iteraciones y mejoras en la aplicación.
