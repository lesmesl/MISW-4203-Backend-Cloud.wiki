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
La IDRL es una organización líder en el ámbito de las carreras de drones FPV, buscando promover el talento y la innovación a nivel global. Para ello, ha lanzado el FPV Enthusiast Tour - IDRL, una serie de eventos en ocho países de América Latina que brindan a los pilotos aficionados la oportunidad de competir internacionalmente. La clasificación para este tour requiere una plataforma web avanzada que permita a los pilotos cargar sus videos de carreras y al público votar por sus favoritos.

Los objetivos de negocio de la plataforma incluyen la creación de un portal fácil de usar para la presentación de videos, la implementación de un sistema de votación robusto, la selección de los 24 mejores pilotos de cada país participante y el fomento de la participación en la comunidad FPV en América Latina.

Las funciones técnicas clave de la plataforma abarcan la presentación y ajuste de videos, la votación pública, una tabla de posiciones dinámica y el registro de usuarios. Es crucial que la edición de videos se realice a través de tareas asíncronas o en batch para evitar tiempos de espera en el procesamiento.

Como parte del desarrollo, es necesario implementar el backend REST de la aplicación web, con un enfoque en la escalabilidad para soportar varios cientos de miles de usuarios. Las pruebas de carga son esenciales para evaluar la capacidad de procesamiento, tiempos de respuesta y concurrencia de usuarios, asegurando que la plataforma responda rápidamente y maneje adecuadamente la carga esperada.

- [Wiki del Proyecto](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki)
- [Readme](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/README.md)

## Requerimientos
###  **Objetivos de Negocio:**
  - Crear una plataforma fácil de usar para la presentación de videos de carreras de drones.
  - Implementar un sistema de votación para que los espectadores puedan votar por sus videos favoritos.
  - Seleccionar los 24 mejores pilotos de cada país participante basado en los resultados de la votación.


### **Funciones Técnicas Clave:**

* Presentación de videos: Los pilotos pueden cargar sus videos de carreras de drones FPV en la plataforma.
* Ajuste de los videos: Cada video debe ser recortado a una duración máxima de 20 segundos y tener una relación de aspecto de 16:9. Además, debe agregarse como frame inicial y final el logo de la International FPV Drone Racing League (IDRL).
* Votación pública: Los visitantes pueden ver y votar por sus videos favoritos, influenciando así el proceso de selección.
* Tabla de posiciones: Una tabla de posiciones dinámica mantendrá los videos mejor clasificados según los votos del público.
* Registro de usuarios: Los pilotos pueden crear cuentas para subir los videos y seguir su progreso.
* Nota: Dado que se debe evitar que el usuario se quede esperando a que sus videos sean procesados para cumplir con las características mencionadas, la edición se efectúa a través de tareas asíncronas o en batch. Una vez culminado el procesamiento, el estado del archivo se modifica. 

## Planificación
La planificación se organiza en un Backlog consúltelo a través del siguiente enlace al Link: - [**Backlog - Enlace a Project** ]()

## Diseño de Arquitectura 

#### [**Visión de Arquitectura Inicial - Semana 1-2** ]()
   - [Modelo de Contexto]()
   - [Modelo de Dominio]()
   - [Modelo de Componentes]() 
   - [Modelo de Despliegue]() 

## [Diseño de la Arquitectura]() 
- Desarrollo de un backend REST para la aplicación web que soporte la escalabilidad necesaria.
- Integración de tecnologías como Flask, SQLAlchemy, RESTful, Marshmallow, Celery, Redis/RabbitMQ, Kafka (opcional), JWT, Werkzeug, PostgreSQL, Gunicorn y Nginx.

- [Pagina Wiki de Diseño de Arquitectura Escalabilidad]()()
- [Documento: E1 - Arquitectura de la Aplicación ]()
   - [Vista Funcional (Estilo Microservicios)]()
   - [Vista de Despliegue]()
   - [Vista de Información](h)
   - [Vista de Concurrencia]()


## Desarrollo e Implementación
- Implementación del backend REST utilizando el stack tecnológico definido.
- Desarrollo de funcionalidades para la presentación y ajuste de videos, votación pública, tabla de posiciones y registro de usuarios.
- Implementación de tareas asíncronas o en batch para la edición de videos.

## Pruebas de Carga y Análisis de Capacidad
- Ejecución de pruebas de carga para evaluar métricas como capacidad de procesamiento, tiempos de respuesta y concurrencia de usuarios.
- Análisis del comportamiento de la aplicación y su infraestructura ante diversos niveles de carga de usuarios.

## Despliegue y Sustentación
- Despliegue de la aplicación web en un ambiente de producción utilizando Gunicorn y Nginx.
- Realización de ajustes y optimizaciones basados en los resultados de las pruebas de carga y el feedback de los usuarios.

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
