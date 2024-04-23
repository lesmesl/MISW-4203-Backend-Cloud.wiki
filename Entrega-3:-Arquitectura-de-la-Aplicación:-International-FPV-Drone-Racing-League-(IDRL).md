# Entrega 3: Arquitectura de la Aplicación: International FPV Drone Racing League (IDRL)

## Objetivo

## Descripción 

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


- [Wiki del Proyecto](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki)
- [Readme](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/README.md)


## Requerimientos
###  **Objetivos de Negocio:**
  - Crear una plataforma fácil de usar para la presentación de videos de carreras de drones.
  - Implementar un sistema de votación para que los espectadores puedan votar por sus videos favoritos.
  - Seleccionar los 24 mejores pilotos de cada país participante basado en los resultados de la votación.
  - Fomentar la participación y el compromiso dentro de la comunidad FPV en América Latina.
  - Posicionar a IDRL como un líder en la escena internacional de carreras de drones FPV.

### Objetivos del despliegue 
L 

### **Funciones Técnicas Clave:**

- **Registro de usuarios:** Los pilotos pueden crear cuentas para subir los videos y seguir su progreso.
- **Presentación de videos:** Los pilotos pueden cargar sus videos de carreras de drones FPV en la plataforma.
- **Ajuste de los videos:** Cada video debe ser recortado a una duración máxima de 20 segundos y tener una relación de aspecto de 16:9. Además, debe agregarse como frame inicial y final el logo de la International FPV Drone Racing League (IDRL).
- **Votación pública:** Los visitantes pueden ver y votar por sus videos favoritos, influenciando el proceso de selección.
- **Tabla de posiciones:** Una tabla de posiciones dinámica mantendrá los videos mejor clasificados basados en los votos del público.

_Nota: Dado que se debe evitar que el usuario se quede esperando a que sus videos sean procesados según las características mencionadas, la edición se efectúa a través de tareas asíncronas o en batch. Una vez culminado el procesamiento, el estado del archivo se modifica._



## Arquitectura de la Solución

#### [**Diseño de la Arquitectura Inicial Semana 1-2**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Arquitectura-de-la-Aplicaci%C3%B3n:--International-FPV-Drone-Racing-League-(IDRL))
  * [**Página Wiki E1- Arquitectura de la Aplicación Semana 1-2**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-1:-Arquitectura-de-la-Aplicaci%C3%B3n:--International-FPV-Drone-Racing-League-(IDRL))
  * **Arquitectura Inicial Semana 1-2** 
   * [Vista Funcional - Semana 1-2](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/78b516c6-ab82-43e4-9a8e-67de17aa9970)
   * [Vista Despliegue - Semana 1-2](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/10b0403e-305b-4727-9343-b86ad3803150)

### Arquitectura Semana 3
[Video Explicativo](https://www.loom.com/share/450b37fd483f436c989ddeb7b741f849?sid=e89b60f6-928b-4302-a11d-c4e66d307e0a)
[Diagrama de despliegue](https://github-production-user-asset-6210df.s3.amazonaws.com/22087913/324313640-6e1475a1-95b5-46d9-82fb-88ae11dfc438.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240422%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240422T045759Z&X-Amz-Expires=300&X-Amz-Signature=dd0b7bcbea2cfb3c662404d13d0fd08ab3e4d94ea383f1cd66b34b5825eb37ef&X-Amz-SignedHeaders=host&actor_id=142738381&key_id=0&repo_id=784406232)


### Arquitectura refinada de la aplicación Semana 3
La arquitectura desplegada en GCP consta de las siguientes instancias y servicios:   
* Web Server: Una instancia Compute Engine dedicada a alojar la API del servidor web.
* Worker: Una instancia Compute Engine destinada al procesamiento de trabajos en segundo plano, como la edición de videos.
* File Server: Otra instancia Compute Engine utilizada como servidor NFS para el almacenamiento de archivos.
* Base de datos: Un servicio Cloud SQL que gestiona la persistencia de datos transaccionales.
  * [Vista Despliegue - Semana 3](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/e200ac77-9e2d-49af-9200-65c706690ae0)


* Cambios y Mejoras Implementadas
 - Se han realizado optimizaciones para mejorar el rendimiento y la escalabilidad de la plataforma:

- Ajustes en la configuración del servidor web para manejar mejor las sesiones de usuario.
- Mejoras en la gestión de la base de datos para incrementar la eficiencia en operaciones bajo carga. 



## Arquitectura Semana 4-5  



##  Desarrollo e Implementación



## Pruebas de Carga y Escalabilidad


## Conclusiones derivadas de las pruebas de estrés ejecutadas


## Consideraciones adicionales para continuar escalando la aplicación



## Modificaciones de las características de los recursos empleados

### Características de los Recursos Empleados

## Limitaciones del desarrollo realizado




