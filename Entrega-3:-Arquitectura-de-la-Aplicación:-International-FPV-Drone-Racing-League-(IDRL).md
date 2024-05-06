# Entrega 3: Arquitectura de la Aplicación: International FPV Drone Racing League (IDRL)

## Objetivo

En esta entrega, nos centramos en escalar la capa web de nuestra aplicación para la International FPV Drone Racing League (IDRL), asegurando que pueda manejar eficientemente un volumen creciente de tráfico y demandas de procesamiento. Implementamos políticas de autoscaling, utilizamos balanceadores de carga y configuramos almacenamiento en la nube escalable.

## Descripción 

Esta fase del proyecto se dedicó a optimizar y escalar la infraestructura tecnológica para soportar un mayor número de usuarios y procesos simultáneos, mejorando la capacidad de respuesta y la eficiencia del sistema.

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

La IDRL busca proporcionar una plataforma robusta y escalable que permita a los usuarios subir y consultar videos de carreras de drones, promoviendo la competencia y el engagement en la comunidad FPV.
- [Wiki del Proyecto](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki)
- [Readme](https://github.com/lesmesl/MISW-4203-Backend-Cloud/blob/main/README.md)


## Requerimientos
###  **Objetivos de Negocio:**
  - Crear una plataforma fácil de usar para la presentación de videos de carreras de drones.
  - Implementar un sistema de votación para que los espectadores puedan votar por sus videos favoritos.
  - Seleccionar los 24 mejores pilotos de cada país participante basado en los resultados de la votación.
  - Fomentar la participación y el compromiso dentro de la comunidad FPV en América Latina.
  - Posicionar a IDRL como un líder en la escena internacional de carreras de drones FPV.

### Objetivos de la entrega 3 

Nos centramos en escalar la capa web de nuestra aplicación para la International FPV Drone Racing League (IDRL), asegurando que pueda manejar eficientemente un volumen creciente de tráfico y demandas de procesamiento. Implementamos políticas de autoscaling, utilizamos balanceadores de carga y configuramos almacenamiento en la nube escalable.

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


### [**Arquitectura Semana 4-5  - Entrega 3**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-3:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))  

Durante las semanas 4 y 5, realizamos importantes mejoras en la arquitectura para aumentar la capacidad y eficiencia del sistema:
 * [Pagina de la Wiki - Entrega 3: Arquitectura de la Aplicación](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-3:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))
 * Diagrama de Despliegue Semana 4-5

<img width="848" alt="image" src="https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142738381/bd5246d2-f991-4546-9297-78ad6d2e12aa">
 * [**Video Entrega 3 - Arquitectura de la Aplicación**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EWjA7jGgEo5JkeWVB-r--5IBsmiTgNZ1CCwof8_22-d5sA?e=OHEwlj)

* **Cambios y Mejoras Implementadas**: Realizamos una serie de cambios y mejoras significativas en la arquitectura de la aplicación. Estos cambios estaban enfocados en optimizar tanto el rendimiento como la escalabilidad de la plataforma para manejar un incremento en el tráfico de usuarios y en la carga de procesamiento de datos:
  * Optimizaciones del Servidor Web
    * Autoscaling: Incorporar las políticas de autoscaling para los servidores web que alojan nuestra API, basándonos en métricas precisas de uso de CPU y memoria, permitiendo una respuesta más ágil durante picos de demanda.
    * Balanceo de Carga: Configuración del balanceador de carga para optimizar la distribución de tráfico y mejorar la eficiencia de respuesta.
  * Mejoras en la Base de Datos
    * Optimización de Consultas: Refinamos las consultas para acelerar las operaciones y reducir la carga en la base de datos.
  * Actualización del Almacenamiento de Archivos
    * Cloud Storage: Gestión del manejo de archivos de videos para agilizar las operaciones de carga, consulta y descarga.
    * Gestión de Recursos y Monitorización: Se gestiona la monitorización con alertas para identificar y resolver rápidamente problemas de rendimiento o seguridad. Posteriormente, optimizamos la automatización para una gestión más eficiente y adaptativa de los recursos.

##  Desarrollo e Implementación
* **Despliegue de la aplicación con escalabilidad en la capa web**
  * Actividades requeridas para Despliegue de la Aplicación con escalabilidad en la capa web
    * [Pagina de la wiki Entrega 3: Escalabilidad en la Capa Web - Diseño e Implementación de una Aplicación Web Escalabre en Nube Pública en GCP](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-3:-Escalabilidad-en-la-Capa-Web-%E2%80%90-Dise%C3%B1o-e-Implementaci%C3%B3n-de-una-Aplicaci%C3%B3n-Web-Escalabre-en-Nube-P%C3%BAblica)
    * [Video Sustentación Semanas 4 – 5: Entrega 3 - Diseño e Implementación de una Aplicación Web Escalable en la Nube Pública – Escalabilidad en la Capa Web](https://www.youtube.com/watch?v=-Xvuzik59Ms&ab_channel=LesmesWeb)

## Pruebas de Carga y Escalabilidad
* **Análisis de Capacidad**
  * [Pagina de la Wiki de Documentación - E3: Analisis de Capacidad](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-3:-An%C3%A1lisis-de-Capacidad)
  * [**Video de Escenario 1**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EaPesB9r-btIoGh5TINIyEYBYoqD-uOyKetB8HUU_7dlxg?e=PS1b3N) 
  * [**Video de Escenario 2**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EUR_6MJ2JI5MhUG23Rj8eOwBBxr4yB5-V2VzB-npi3vx2w?e=gk70sn)

## Conclusiones derivadas de las pruebas de estrés ejecutadas
Las pruebas de estrés realizadas proporcionaron insights importantes sobre la capacidad de la aplicación para manejar cargas elevadas:
- **Resiliencia y Estabilidad:** La aplicación demostró una excelente resistencia y estabilidad bajo cargas de usuario intensas.
- **Rendimiento de la Base de Datos:** Las optimizaciones implementadas en Cloud SQL ayudaron a manejar un mayor volumen de transacciones eficientemente, aunque se identificaron oportunidades para mejorar la gestión de conexiones durante picos de carga.
- **Tiempos de Respuesta:** A pesar de las mejoras generales, los tiempos de respuesta en escenarios de carga máxima pueden beneficiarse de optimizaciones adicionales, particularmente en procesos que involucran interacciones con el almacenamiento de archivos.

## Consideraciones adicionales para continuar escalando la aplicación
Para facilitar un crecimiento continuo y eficiente de la aplicación, recomendamos las siguientes estrategias:
- **Expansión de Infraestructura:** Investigar el uso de tecnologías de contenedores para una mejor autoscaling y gestión de recursos.
- **Mejoras en Caching:** Extender las implementaciones de caching para reducir la carga en la base de datos y mejorar los tiempos de respuesta.
- **Optimización Continua de Recursos:** Seguir revisando y ajustando los parámetros de los recursos para maximizar la eficiencia.

## Modificaciones de las características de los recursos empleados
Durante este periodo, se ajustaron varios recursos para mejorar el rendimiento y la escalabilidad:
- **Servidores Web:** Se incrementaron la cantidad y capacidad de las instancias de Compute Engine para los servidores web.
- **Base de Datos:** Se aumentaron los recursos de Cloud SQL para soportar un mayor volumen de transacciones.
- **Almacenamiento:** Se expandió la capacidad de Cloud Storage, mejorando la configuración de seguridad y acceso.

### Características de los Recursos Empleados
Durante las semanas 4-5 de la Entrega 3, hicimos varias modificaciones a los recursos empleados en nuestra infraestructura para mejorar la escalabilidad y el rendimiento de la aplicación IDRL. A continuación, se detallan las características principales de los recursos utilizados:

#### Servidores Web
- **Tipo de Instancia:** Utilizamos instancias Compute Engine en Google Cloud Platform.
- **Configuración:** Cada instancia está equipada con 2 vCPU y 4 GiB de RAM para manejar eficientemente el tráfico web.
- **Autoscaling:** Configurado para escalar automáticamente basado en la carga, con políticas que ajustan el número de instancias activas según la demanda.

#### Base de Datos
- **Servicio:** Cloud SQL de Google Cloud.
- **Tipo de Instancia:** Instancias optimizadas para memoria para mejorar el rendimiento en operaciones de lectura/escritura intensivas.
- **Características:** Backup automático y capacidades de failover para garantizar la disponibilidad y la integridad de los datos.

#### Almacenamiento de Archivos
- **Servicio:** Google Cloud Storage.
- **Configuración:** Buckets configurados para almacenar videos originales y editados, con acceso controlado mediante políticas de seguridad robustas.
- **Optimización:** Implementación de mejores prácticas de seguridad y rendimiento para manejar el acceso y la transferencia de datos grandes.

#### Balanceadores de Carga
- **Servicio:** Google Cloud Load Balancing.
- **Configuración:** Configurados para distribuir uniformemente las solicitudes entrantes a los servidores web disponibles, mejorando la disponibilidad y la respuesta del sistema.

#### Monitoreo y Operaciones
- **Herramientas:** Utilizamos Google Cloud Monitoring y Logging para supervisar el rendimiento y la salud del sistema en tiempo real.
- **Alertas:** Configuración de alertas proactivas para detectar y responder a condiciones anormales de operación o rendimiento.

## Limitaciones del desarrollo realizado
Identificamos varias limitaciones durante el desarrollo que influyen en nuestra capacidad para realizar optimizaciones adicionales:
- **Complejidad de la Configuración:** La configuración de la infraestructura escalable ha sido compleja y consume significativos recursos y tiempo.
- **Dependencia de Servicios Externos:** La dependencia de servicios gestionados limita nuestra capacidad para realizar ajustes directos y personalizados en algunos aspectos del sistema.
- **Retos de Integración:** La integración de diversos servicios y herramientas, aunque poderosa, ha presentado desafíos de compatibilidad y estabilidad.


