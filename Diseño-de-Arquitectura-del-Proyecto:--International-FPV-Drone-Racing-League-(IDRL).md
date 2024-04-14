# Diseño de Arquitectura del Proyecto: International FPV Drone Racing League (IDRL) 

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

* Presentación de videos: Los pilotos pueden cargar sus videos de carreras de drones FPV en la plataforma.
* Ajuste de los videos: Cada video debe ser recortado a una duración máxima de 20 segundos y tener una relación de aspecto de 16:9. Además, debe agregarse como frame inicial y final el logo de la International FPV Drone Racing League (IDRL).
* Votación pública: Los visitantes pueden ver y votar por sus videos favoritos, influenciando así el proceso de selección.
* Tabla de posiciones: Una tabla de posiciones dinámica mantendrá los videos mejor clasificados según los votos del público.
* Registro de usuarios: Los pilotos pueden crear cuentas para subir los videos y seguir su progreso.
* Nota: Dado que se debe evitar que el usuario se quede esperando a que sus videos sean procesados para cumplir con las características mencionadas, la edición se efectúa a través de tareas asíncronas o en batch. Una vez culminado el procesamiento, el estado del archivo se modifica. 

## Planificación
La planificación se organiza en un Backlog consúltelo a través del siguiente enlace al Link: - [**Backlog - Enlace a Project** ]()

## [Diseño de la Arquitectura](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Dise%C3%B1o-de-Arquitectura-del-Proyecto:--International-FPV-Drone-Racing-League-(IDRL)#despliegue-y-sustentaci%C3%B3n) 
- Desarrollo de un backend REST para la aplicación web que soporte la escalabilidad necesaria.
- Integración de tecnologías como Flask, SQLAlchemy, RESTful, Marshmallow, Celery, Redis/RabbitMQ, JWT, Werkzeug, PostgreSQL, etc.
* [Arquitectura de la Aplicación](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Dise%C3%B1o-de-Arquitectura-del-Proyecto:--International-FPV-Drone-Racing-League-(IDRL)#despliegue-y-sustentaci%C3%B3n)  
  * [Documento E1 - Arquitectura de la Aplicación]()
  * [Pagina Wiki E1- Arquitectura de la Aplicación](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Dise%C3%B1o-de-Arquitectura-del-Proyecto:--International-FPV-Drone-Racing-League-(IDRL)#despliegue-y-sustentaci%C3%B3n)
  * Diagramas
   - [Vista Funcional (Estilo Microservicios)]()

<img width="946" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/8bd29062-e3bd-4509-8f09-bb4dce21709b">


   - [Vista de Despliegue]()

<img width="668" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/10b0403e-305b-4727-9343-b86ad3803150">



   - [Vista de Información]()
   - [Vista de Concurrencia]()

## [Desarrollo e Implementación](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Backend-REST---Procesamiento-As%C3%ADncrono)
* Aplicación web con funcionalidades básicas implementadas.
  * Backend REST desarrollado para la aplicación.
    * [Código](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Backend-REST---Procesamiento-As%C3%ADncrono)
    * [Pagina WIKI Entrega 1: Backend REST + Procesamiento Asíncrono ](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Backend-REST---Procesamiento-As%C3%ADncrono)
  * Procesos asíncronos para la edición de videos implementados.
    * [Código](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Backend-REST---Procesamiento-As%C3%ADncrono)
    * [Pagina WIKI Entrega 1: Backend REST + Procesamiento Asíncrono](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Backend-REST---Procesamiento-As%C3%ADncrono)
  * Configuración del entorno de desarrollo y despliegue en un servidor tradicional.
  * Documentación en Postman de la API REST
    * [Código]()
    * [Pagina WIKI Entrega 1: Documentación en Postman]()

## [Pruebas de Carga y Análisis de Capacidad](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-An%C3%A1lisis-de-Capacidad)
* [Análisis de Capacidad](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-An%C3%A1lisis-de-Capacidad)
  * [Documento E1 - Plan de Análisis de Capacidad]()
  * [Pagina Wiki E1 - Plan de Análisis de Capacidad](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-An%C3%A1lisis-de-Capacidad)

## Despliegue y Sustentación
* [Manual de configuración del entorno de desarrollo y despliegue]()
* [Sustentación y videos]()


## Gestión de Cambios 
| ID  | Tipo          | Cambio                                             | Impacto                                           | Decisión                                             |
|-----|---------------|----------------------------------------------------|---------------------------------------------------|------------------------------------------------------|
| C1  | Tecnología    | Implementación de la API REST para la plataforma.  | Requiere diseño y desarrollo del backend RESTful. | Adoptar Flask para el desarrollo de la API REST.     |
| C2  | Funcionalidad | Adición de la funcionalidad de votación pública.   | Aumento en la carga del servidor durante eventos. | Escalar los recursos del servidor durante eventos.   |
| C3  | Seguridad     | Implementación de autenticación JWT para la API.  | Requiere manejo seguro de tokens en el cliente.   | Utilizar Flask-JWT-Extended para la gestión de JWT. |
| C4  | Rendimiento   | Optimización de consultas para la tabla de posiciones. | Reducción de tiempos de respuesta.               | Revisar y optimizar las consultas SQL.                |
| C5  | Escalabilidad | Adaptación de la API para soportar tareas asíncronas. | Mejora en el manejo de la carga del servidor.    | Integrar Celery para la ejecución de tareas asíncronas. |
| C6  | Infraestructura | Migración a servicios en la nube para escalabilidad y disponibilidad. | Mayor flexibilidad y capacidad de escalado.      | Utilizar AWS/GCP para alojar la aplicación y la base de datos. |
| C7  | Despliegue    | Implementación de contenedores Docker para despliegue consistente. | Facilita la portabilidad y el despliegue.         | Desarrollar y configurar Dockerfiles y docker-compose. |
| C8  | Monitoreo     | Integración de herramientas de monitoreo y registro. | Mejora en la detección y resolución de problemas. | Configurar herramientas para monitoreo.       |
