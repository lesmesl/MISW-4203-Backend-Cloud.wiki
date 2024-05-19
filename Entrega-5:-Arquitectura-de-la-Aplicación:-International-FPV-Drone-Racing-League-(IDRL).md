# Entrega 5: Arquitectura de la Aplicación: International FPV Drone Racing League (IDRL)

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
|                 | Camilo Lesmes  | Desarrollador |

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

### Objetivos de la entrega 4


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



### [**Arquitectura Semana 7-8  - Entrega 5**]() 
 * [**Pagina de la Wiki - Entrega 5: Arquitectura de la Aplicación**]()
 * [**Diagrama de Despliegue Semanas 7-8 Entrega5 - Link Imagen**]()
 * ![Diagrama de Despliegue Entrega 5]()

 * [**Video Entrega 5 - Arquitectura de la Aplicación**]()


##### Cambios y Mejoras Implementadas

##  Desarrollo e Implementación

* **Modelo de Despliegue - Despliegue PaaS**
  * **Actividades requeridas para Despliegue PaaS en GCP**
    * [**Pagina de la wiki Entrega 5:**]()
    * [**Release API Entrega 5**]() 
    * [**Workspace de Colecciones Postman: IDRL API**](https://www.postman.com/speeding-sunset-217733/workspace/public-idrl-api-uniandes/collection/5831053-9e42e5ab-53d2-4fc6-9081-d4d3a481e191) 
    * [**Documento PDF Manual Despliegue Entrega 5**]()
    * [**Video Sustentación Semana 7-8: Entrega 5**]()

## Pruebas de Carga y Escalabilidad
* **Análisis de Capacidad**
  * [**Pagina de la Wiki de Documentación - E5: Analisis de Capacidad**]()


## Conclusiones derivadas de las pruebas de estrés ejecutadas


## Consideraciones adicionales para continuar escalando la aplicación


## Modificaciones de las características de los recursos empleados


### Características de los Recursos Empleados

## Limitaciones del desarrollo realizado
