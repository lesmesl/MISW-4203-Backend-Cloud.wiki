# Entrega 1: Arquitectura de la Aplicación: International FPV Drone Racing League (IDRL)

## Objetivo
* Documentar la estrategia de arquitectura para la aplicación web de la International FPV Drone Racing League (IDRL), garantizando una solución escalable, segura y eficiente.

## Descripción 
Este documento detalla la arquitectura propuesta para el desarrollo de la plataforma web de la IDRL, enfocándose en las vistas  funcional y de despliegue.


## Información del Equipo de Desarrollo

| **Proyecto**        | International FPV Drone Racing League (IDRL)   |                     |
|-----------------|---------------------|---------------------|
| **Grupo**       |       Grupo 16      |                     |
| **Integrantes** | **Nombre**          | **Rol**             |
|                 | Anderson Rodriguez  | Desarrollador        |
|                 | Pedro Buitrago | Desarrollador |
|                 | Irina Sinning  | Desarrollador  |
|                 |Camilo Lesmes  | Desarrollador |


## Contexto del Problema
La IDRL busca promover el deporte de carreras de drones FPV a nivel global. Para facilitar la clasificación al FPV Enthusiast Tour - IDRL, se requiere desarrollar una plataforma web donde los pilotos puedan cargar sus videos y el público vote por sus favoritos. La solución debe ser escalable para soportar cientos de miles de usuarios y proporcionar una experiencia de usuario óptima.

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


## [Diseño de la Arquitectura](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Arquitectura-de-la-Aplicaci%C3%B3n:--International-FPV-Drone-Racing-League-(IDRL)) 
- Desarrollo de un backend REST para la aplicación web que soporte la escalabilidad necesaria.
- Integración de tecnologías como Flask, SQLAlchemy, RESTful, Marshmallow, RabbitMQ, JWT, Werkzeug, PostgreSQL, etc.

* **Arquitectura de la Aplicación**
    * [**Página Wiki E1- Arquitectura de la Aplicación**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Arquitectura-de-la-Aplicaci%C3%B3n:--International-FPV-Drone-Racing-League-(IDRL))
     * [**E1 - Arquitectura de la Aplicación.pdf**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/14972150/E1.-.Arquitectura.de.la.Aplicacion.pdf)
     * [**Video de demostracion de Proyecto - API + Procesos asíncronos y Colecciones en Postman, Arquitectura y Análisis de Capacidad**](https://www.youtube.com/watch?v=IJIeDC9ll08)

 * **Diagramas**
   * Vista Funcional: 
<img width="1054" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/78b516c6-ab82-43e4-9a8e-67de17aa9970">






  * Vista de Despliegue: 
<img width="668" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/10b0403e-305b-4727-9343-b86ad3803150">

##  Desarrollo e Implementación

* **Aplicación web con funcionalidades básicas implementadas**.
  * **Backend REST desarrollado para la aplicación**.
    * [**Pagina WIKI Entrega 1: Backend REST + Procesamiento Asíncrono**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Backend-REST---Procesamiento-As%C3%ADncrono)
    * [**Código API.py**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/api.py)
    * [**Video de demostracion de Proyecto - API**](https://www.youtube.com/watch?v=IJIeDC9ll08)
  * **Procesos asíncronos para la edición de videos implementados**.
    * [**Página WIKI Entrega 1: Backend REST + Procesamiento Asíncrono**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Backend-REST---Procesamiento-As%C3%ADncrono)
    * [**Código de API.py + Procesos asíncronos**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/api.py)
    * [**Video de demostracion de Proyecto - API + Procesos asíncronos**](https://www.youtube.com/watch?v=IJIeDC9ll08)
  * **Documentación en Postman de la API REST**
    * [**Página WIKI Entrega 1: Documentación en Postman**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Documentaci%C3%B3n-en-Postman-de-la-API-REST)
    * [**Workspace de Colecciones Postman: IDRL API**](https://www.postman.com/speeding-sunset-217733/workspace/public-idrl-api-uniandes/collection/5831053-9e42e5ab-53d2-4fc6-9081-d4d3a481e191)
    * [**Código de Colecciones Postman: IDRL API.postman_collection.json**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/IDRL%20API.postman_collection.json)
    * [**Código de Environment backend Cloud.postman_environment.json**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/Environment%20backend%20Cloud.postman_environment.json)
    * [**Video de demostracion de Proyecto - API + Procesos asíncronos y Colecciones en Postman**](https://www.youtube.com/watch?v=IJIeDC9ll08)

##  Análisis de Capacidad
* **Análisis de Capacidad** 
     * [**Pagina Wiki E1 - Plan de Análisis de Capacidad**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-An%C3%A1lisis-de-Capacidad)
     * [**E1 - Plan de Análisis de Capacidad.pdf**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/14971625/E1.-.Plan.de.Analisis.de.Capacidad.pdf)
     * [**Video de demostracion de Proyecto - API + Procesos asíncronos y Colecciones en Postman, Arquitectura y Análisis de Capacidad**](https://www.youtube.com/watch?v=IJIeDC9ll08)

## Despliegue y Sustentación
* [Manual de configuración del entorno de desarrollo y despliegue](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Manual-de-Configuraci%C3%B3n-del-Entorno-de-Desarrollo-y-Despliegue)
* [Video Sustentación Semanas 1 – 2: Entrega 1 Aplicaciones Web Escalables en un Entorno Tradicional](https://www.youtube.com/watch?v=IJIeDC9ll08)


## Gestión de Cambios 
| ID  | Tipo          | Cambio                                             | Impacto                                           | Decisión                                             |
|-----|---------------|----------------------------------------------------|---------------------------------------------------|------------------------------------------------------|
| C1  | Tecnología    | Implementación de la API REST para la plataforma.  | Requiere diseño y desarrollo del backend RESTful. | Adoptar Flask para el desarrollo de la API REST.     |
| C2  | Funcionalidad | Adición de la funcionalidad de votación pública.   | Aumento en la carga del servidor durante eventos. | Escalar los recursos del servidor durante eventos.   |
| C3  | Seguridad     | Implementación de autenticación JWT para la API.  | Requiere manejo seguro de tokens en el cliente.   | Utilizar Flask-JWT-Extended para la gestión de JWT. |
| C4  | Rendimiento   | Optimización de consultas para la tabla de posiciones. | Reducción de tiempos de respuesta.               | Revisar y optimizar las consultas SQL.                |
| C5  | Escalabilidad | Adaptación de la API para soportar tareas asíncronas. | Mejora en el manejo de la carga del servidor.    | Integrar Rabbit para la ejecución de tareas asíncronas. |
| C6  | Infraestructura | Migración a servicios en la nube para escalabilidad y disponibilidad. | Mayor flexibilidad y capacidad de escalado.      | Utilizar una plataforma para alojar la aplicación y la base de datos. |
| C7  | Despliegue    | Implementación de contenedores Docker para despliegue consistente. | Facilita la portabilidad y el despliegue.         | Desarrollar y configurar Dockerfiles y docker-compose. |
| C8  | Monitoreo     | Integración de herramientas de monitoreo y registro. | Mejora en la detección y resolución de problemas. | Explorar herramientas para próximamente configurar herramientas para monitoreo.    |
