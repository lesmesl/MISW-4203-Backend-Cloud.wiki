# Entrega 4: Arquitectura de la Aplicación: International FPV Drone Racing League (IDRL)

## Objetivo

En esta entrega, el objetivo es escalar la aplicación web del proyecto IDRL utilizando los recursos de infraestructura de GCP (Google Cloud Platform) para manejar una alta demanda de usuarios. Queremos asegurarnos de que el backend sea capaz de responder a las necesidades de concurrencia mediante el diseño e implementación de políticas de autoscaling, balanceo de carga y la comunicación efectiva entre servidores web y procesos batch.

## Descripción 

El enfoque en esta entrega es ajustar la arquitectura de la aplicación para escalarla automáticamente con base en la demanda. Mejorando la capacidad de respuesta y la eficiencia del sistema.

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

La IDRL quiere crear una plataforma robusta y escalable para que los usuarios suban y consulten videos de carreras de drones, fomentando la competencia y el compromiso en la comunidad FPV.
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
* Configurar un balanceador de carga para distribuir el tráfico entre varios servidores web.
* Establecer condiciones de escalamiento con monitoreo, autoscaling y balanceo de carga.
* Configurar autoscaling para los servidores de procesamiento batch utilizando Cloud Monitoring, autoscaling y colas de mensajes.
* Establecer comunicación entre servidores web y procesos batch mediante colas de mensajes.
* Configurar el balanceador de carga y los nodos para desplegarlos en dos zonas de disponibilidad en GCP.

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

### [**Arquitectura Semana 6  - Entrega 4**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-4:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL)) 
 * [**Pagina de la Wiki - Entrega 4: Arquitectura de la Aplicación**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-4:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))
 * [**Diagrama de Despliegue Semana 6 - Link Imagen**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/5fbd2e07-ee27-4d56-9684-2ae411e9be10)
 * ![Diagrama de Despliegue de Aplicacion GCP (1)](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/5fbd2e07-ee27-4d56-9684-2ae411e9be10)

El diagrama muestra la estructura actualizada para la versión de la aplicación de la International FPV Drone Racing League. Los clientes realizan solicitudes a través de un API Gateway que redirige al balanceador de carga de Google Cloud, optimizando la distribución del tráfico hacia múltiples instancias API autoescalables. Este sistema mejora la eficiencia y capacidad de respuesta. Los datos se manejan con Cloud SQL y el servicio de mensajería Rabbit, ambos con reglas de firewall para mayor seguridad. Se integra Cloud Pub/Sub para una comunicación efectiva entre los servicios, y los workers autoescalables procesan tareas, soportados por almacenamiento en Cloud Storage. Esta arquitectura garantiza escalabilidad, manejo eficiente de la carga y alta disponibilidad.
 * [**Video Entrega 4 - Arquitectura de la Aplicación**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EVM45HdGs6NJtkulXuZJBJIBWRR-Sy1BMXdSg-e65ZPUnA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=fMc5BO)


##### Cambios y Mejoras Implementadas

* **Cloud Pub/Sub**: Se implementa para gestión de actividades cruciales como mediador en la comunicación entre la API y los workers. Cuando la API recibe solicitudes de procesamiento de videos, publica mensajes en un tema específico de Pub/Sub. Estos mensajes son luego consumidos por los workers autoescalables, que están suscritos a dicho tema. Este diseño asegura que el procesamiento de videos se realice de manera eficiente y escalable. La implementación de Cloud Pub/Sub facilita una gestión de carga distribuida, permitiendo a los workers manejar las solicitudes de manera asincrónica y balanceada. 

* **Optimización de Autoscaling:** Se implementaron nuevas reglas para el ajuste dinámico de servidores web y workers, asegurando que las instancias se escalen automáticamente en función del tráfico y la carga de trabajo. Esto permitió mantener la capacidad de respuesta sin sobredimensionar los recursos.

* **Mejora en la Eficiencia de Workers:** Los workers ahora usan un algoritmo optimizado para gestionar la manipulación y el procesamiento de videos, lo que resultó en una reducción significativa del tiempo de procesamiento para archivos grandes. Además, se aumentaron las instancias disponibles para manejar más tareas concurrentes.

* **Balanceo de Carga Mejorado:** La configuración del balanceador de carga se ajustó para distribuir de manera más equitativa el tráfico entre los servidores web, reduciendo la latencia de las solicitudes y evitando el sobrecargado de servidores individuales.

* **Monitoreo Detallado:** Se habilitaron alertas personalizadas en Cloud Monitoring para identificar rápidamente puntos de congestión o cuellos de botella. Esto incluye el monitoreo del uso de CPU, memoria, tiempo de respuesta de la base de datos y las colas de procesamiento de mensajes.

##  Desarrollo e Implementación

* **Modelo de Despliegue - Escalabilidad en el Backend**
  * **Actividades requeridas para Despliegue de la Aplicación Web con Escalabilidad en el Backend**
    * [Pagina de la wiki Entrega 4: Escalabilidad en el Backend ‐ Diseño e Implementación de una Aplicación Web Escalable en la Nube Pública en GCP](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-4:-Escalabilidad-en-el-Backend-%E2%80%90-Dise%C3%B1o-e-Implementaci%C3%B3n-de-una-Aplicaci%C3%B3n-Web-Escalable-en-la-Nube-P%C3%BAblica)
    * [**Release API Entrega 4**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/releases/tag/v4.0) 
    * [**Workspace de Colecciones Postman: IDRL API**](https://www.postman.com/speeding-sunset-217733/workspace/public-idrl-api-uniandes/collection/5831053-9e42e5ab-53d2-4fc6-9081-d4d3a481e191) 
    * [Documento PDF Manual Despliegue Entrega 4 - Escalabilidad Backend](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/15287833/Documento.de.manual.de.despliegue.pub.sub.pdf)
    * [Video Sustentación Semana 6: Entrega 4 - Diseño e Implementación de una Aplicación Web Escalable en la Nube Pública – Escalabilidad en el Backend](https://www.loom.com/share/21bed97fa4bd46bf8f4097e307505747)

## Pruebas de Carga y Escalabilidad
* **Análisis de Capacidad**
  * [Pagina de la Wiki de Documentación - E4: Analisis de Capacidad](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-4:-An%C3%A1lisis-de-Capacidad-%E2%80%90-Escalabilidad-en-el-Backend-Dise%C3%B1o-e-Implementaci%C3%B3n-de-Una-Aplicaci%C3%B3n-Web-Escalable-en-la-Nube-P%C3%BAblica)
     * [Sustentación Análisis Capacidad Carga Videos Parte 1 - Entrega 4](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EfO3KAqFZB9KuwdnBx0XNKwBlMcj0RLPwjHr4Birxz4MeQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=ixZAxd)
    * [Sustentación Análisis Capacidad Carga Videos Parte 2 - Entrega 4](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/ERaiiTirk0BMsLoT5Q_f_jkByd6NYkNR1KA6AmzdXmfA6Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=gSir7c)
    * [Sustentación Análisis Capacidad Carga Videos Parte 3 - Entrega 4](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EYZ1f2PteedHp2krJeCvAzQBR-zccGvViWyAVuvqYfH57w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=7DhVQr) 

## Conclusiones derivadas de las pruebas de estrés ejecutadas
Las pruebas de estrés revelaron que la aplicación pudo manejar satisfactoriamente los escenarios de carga previstos, procesando archivos de video de manera concurrente y manteniendo la respuesta ágil del API REST. Sin embargo, también se identificaron algunas áreas para mejorar:
* **Rendimiento de los Workers:** Aunque el procesamiento de videos concurrentes mejoró, los workers aún presentan cierta lentitud al manejar archivos de video de gran tamaño. Esto sugiere la necesidad de un mayor enfoque en optimizar los algoritmos y posiblemente un ajuste de los umbrales de autoscaling para mejorar la concurrencia.
* **Optimización de Base de Datos:** Se notó una ligera latencia en algunas solicitudes al acceder a la base de datos. Esto podría abordarse con índices adicionales, particionando datos históricos o eligiendo una instancia de mayor capacidad.
* **Distribución de Tráfico:** Se necesita un ajuste fino en la configuración del balanceador para evitar un alto tráfico en zonas específicas.

## Consideraciones adicionales para continuar escalando la aplicación
* **Escalabilidad Horizontal:** Evaluar la posibilidad de incrementar el número de servidores web y workers en función de la demanda futura. Este enfoque debería considerar tanto el tráfico previsto como las tendencias históricas.
* **Redundancia:** Incluir redundancia en la capa de almacenamiento de datos y procesamiento de videos para garantizar la continuidad del servicio en caso de fallas.
* **Optimización de Workers:** Mejorar la eficiencia del procesamiento de videos implementando técnicas de paralelismo o procesamiento distribuido, para reducir el tiempo total de ejecución.

## Modificaciones de las características de los recursos empleados
* **Incremento de Instancias de Servidores Web:** Aumentar la cantidad máxima de servidores web configurados en el balanceador de carga, para manejar picos de tráfico.
* **Escalamiento de Workers:** Ajustar los umbrales de autoscaling para el procesamiento batch y añadir nuevas instancias que puedan activarse en caso de una gran carga.
* **Actualización de Base de Datos:** Usar una base de datos con mayor capacidad, almacenamiento y replicación para manejar el crecimiento de los datos y aumentar la disponibilidad.

### Características de los Recursos Empleados
* **Compute Engine:** Instancias con 2 vCPUs, 2 GiB de RAM y 20 GiB de almacenamiento. Las configuraciones más grandes se implementarán en futuras iteraciones.
* **Cloud SQL:** Base de datos relacional en una instancia de desarrollo para almacenar los metadatos de los videos, la información de usuarios y los resultados de votaciones.
* **Cloud Storage:** Almacenamiento de videos originales y procesados en diferentes buckets para la recuperación rápida.
* **Cloud Monitoring:** Monitoreo de las instancias y servicios empleados para generar alertas y análisis de rendimiento.
* **Autoscaling:** Escalamiento automático de servidores web y workers, asegurando la disponibilidad de recursos bajo demanda.
* **Load Balancer:** Distribución de carga entre servidores web mediante el balanceador global de GCP, usando HTTPS para conexiones seguras.
* **Cloud Pub/Sub:** Intercambio de mensajes entre servidores web y workers para sincronizar el procesamiento batch.

## Limitaciones del desarrollo realizado
* **Consumo de Recursos:** Algunas configuraciones de autoscaling pueden generar un alto consumo de créditos. Es importante ajustar las políticas de escalamiento para equilibrar el costo y el rendimiento.
* **Complejidad de Configuración:** La configuración de los servicios de GCP puede ser compleja y requiere ajustes finos para un rendimiento óptimo. El ajuste inadecuado puede resultar en subutilización o sobreutilización de recursos.
* **Integración de Componentes:** La comunicación entre los diferentes componentes puede presentar demoras si no se sincronizan correctamente, lo que exige un diseño cuidadoso de los mensajes y la estructura del flujo de datos. 

