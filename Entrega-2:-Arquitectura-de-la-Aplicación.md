# Entrega 2: Arquitectura de la Aplicación: International FPV Drone Racing League (IDRL)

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
Para esta entrega se busca que La IDRL se busca ampliar el alcance mediante una plataforma en línea que facilite la interacción entre pilotos y aficionados, y a la vez maneje una gran cantidad de datos de manera eficiente y confiable.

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
  - Desarrollar una interfaz amigable y accesible para la carga de videos.
  - Incrementar el alcance de IDRL 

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

### [Diseño de la Arquitectura Semana 3](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-2:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))
   * [**Página Wiki E2- Arquitectura de la Aplicación**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-2:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))
      * [Arquitectura refinada de la aplicación]()
      * [Conclusiones derivadas de las pruebas de estrés ejecutadas]()
      * [Consideraciones adicionales para continuar escalando la aplicación]()
      * [Modificaciones de las características de los recursos empleados]()
      * [Limitaciones del desarrollo realizado]()
   * [**E2 - Arquitectura de la Aplicación.pdf**]()
   * [**Video**]()



### Arquitectura refinada de la aplicación Semana 3
La arquitectura desplegada en GCP consta de las siguientes instancias y servicios:   
* Web Server: Una instancia Compute Engine dedicada a alojar la API del servidor web.
* Worker: Una instancia Compute Engine destinada al procesamiento de trabajos en segundo plano, como la edición de videos.
* File Server: Otra instancia Compute Engine utilizada como servidor NFS para el almacenamiento de archivos.
* Base de datos: Un servicio Cloud SQL que gestiona la persistencia de datos transaccionales.
  * [Vista Despliegue - Semana 3](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/e200ac77-9e2d-49af-9200-65c706690ae0)
)

* Cambios y Mejoras Implementadas
 - Se han realizado optimizaciones para mejorar el rendimiento y la escalabilidad de la plataforma:

- Ajustes en la configuración del servidor web para manejar mejor las sesiones de usuario.
- Mejoras en la gestión de la base de datos para incrementar la eficiencia en operaciones bajo carga. 


##  Desarrollo e Implementación

Se siguieron las mejores prácticas de desarrollo y se utilizó un enfoque iterativo para la implementación de la arquitectura en la nube, garantizando el cumplimiento de los requerimientos funcionales y técnicos.



## Pruebas de Carga y Escalabilidad
Se llevaron a cabo pruebas de estrés utilizando la herramienta JMeter para simular condiciones extremas de uso y evaluar la respuesta del sistema. Los resultados indican que la plataforma puede manejar adecuadamente un número significativo de usuarios concurrentes y cargas pesadas de procesamiento de datos.
Se realizaron pruebas de estrés para evaluar cómo la aplicación maneja cargas extremas. Estas pruebas ayudaron a identificar varios cuellos de botella en el manejo de sesiones y en la gestión de la base de datos bajo carga pesada.



## Conclusiones derivadas de las pruebas de estrés ejecutadas
- La aplicación es capaz de soportar hasta 1000 usuarios concurrentes antes de que el tiempo de respuesta aumente significativamente.
- Se recomendó aumentar el número de instancias de algunos microservicios durante picos de carga.

## Consideraciones adicionales para continuar escalando la aplicación

Para continuar escalando la aplicación y atender a más usuarios, se propone:

- Implementar autoescalado basado en la carga, utilizando contenedores para desplegar microservicios.
- Optimizar las consultas de base de datos y utilizar cachés para respuestas de API comúnmente solicitadas.


## Modificaciones de las características de los recursos empleados

### Características de los Recursos Empleados

- Se aumentó la capacidad de memoria de las instancias que ejecutan la base de datos.
- Se mejoró la configuración de red de los servidores para optimizar el tráfico de entrada y salida.


## Limitaciones del desarrollo realizado

- La integración de algunos microservicios aún presenta desafíos, especialmente en picos de carga.
- La dependencia de un único proveedor de servicios en la nube puede representar un riesgo para la escalabilidad y la disponibilidad.


