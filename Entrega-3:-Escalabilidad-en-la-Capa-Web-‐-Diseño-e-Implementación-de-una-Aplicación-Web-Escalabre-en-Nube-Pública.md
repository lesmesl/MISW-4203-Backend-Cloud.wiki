# Entrega 3: Escalabilidad en la Capa Web - Diseño e Implementación de una Aplicación Web Escalabre en Nube Pública 

## Objetivos
- Conocer y aplicar consideraciones técnicas para escalar la capa web de una aplicación en infraestructura IaaS pública.
- Implementar políticas de autoscaling y utilizar un balanceador de carga para distribuir la carga entre los servidores web.
- Configurar y utilizar almacenamiento de objetos para cumplir con los requisitos de una aplicación web escalable.
- Realizar pruebas de estrés en los servidores web.

## Modelo de Despliegue - Escalabilidad en la Capa Web

- **Compute Engine**: Para servidor web, worker y almacenamiento NFS en instancias de cómputo con 2 vCPU, 2 GiB en RAM y 20 GiB en
almacenamiento. 
- **Cloud SQL**: Para almacenamiento de datos de la aplicación en una base de datos relacional.
- **Cloud Storage**: Para almacenamiento de videos originales y los procesados.
- **Cloud Monitoring**: Para monitoreo de las instancias y los demás servicios empleados.
- **Autoscaling**: : Servicio para escalar la capa web de acuerdo con la demanda de usuarios.
- **Load Balancers**: Distribución de la carga entre los diferentes servidores web


## Actividades Requeridas

#### Despliegue de la aplicación con escalabilidad en la capa web
1. **Despliegue bajo una arquitectura recomendada para aplicaciones escalables sobre GCP.** 
   - Incorporar balanceador de carga y hasta 3 servidores web.
   - Definir políticas de autoscaling.
   - Parametrizar el servicio de balanceo de carga para ejecutar múltiples servidores web.
2. **Estrategia de autoscaling para servidores web** 
   - Definir e implementar una estrategia para que los servidores web escalen de manera automática
   - Establecer condiciones de escalamiento usando monitoreo,  auto-scaling y balanceo de cargas.
3. **Configuración de almacenamiento de objetos para videos de usuarios** 
   - Configurar un bucket en el servicio de almacenamiento de objetos para guardar los videos pertenecientes a los usuarios, tanto los originales como los procesados.
   - Modificar aplicaciones web y worker  tal que los archivos (cargados y editados) se dirijan al contenedor de objetos es decir para dirigir archivos al bucket de Cloud Storage.
   - Emplee cuentas de servicio para conectarse de forma segura
al bucket.
4. **Cumplimiento de requerimientos funcionales y despliegue del proyecto IDRL** 
   - Desplegar la instancia que soporta la capa worker
   - Desplegar la instancia que soporta el sistema de base de datos
   - Validar el funcionamiento de endpoints definidos en la primera entrega.


## Arquitectura de la Aplicación 
* [Pagina de la Wiki de Documentación - E3: Arquitectura de la Aplicación](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-3:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))
"E2-Arquitectura de la aplicación", donde detallamos la arquitectura implementada, analizamos los resultados de las pruebas de estrés y discutimos las estrategias para escalar la aplicación. Este documento también aborda las limitaciones encontradas durante el desarrollo y despliegue.


## Detalles del Modelo de Despliegue - Escalabilidad en la Capa Web


## Proceso de Implementación


## Análisis de Capacidad
* [Pagina de la Wiki de Documentación - E3: Analisis de Capacidad](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-3:-An%C3%A1lisis-de-Capacidad)
- Documento a entregado: "E3-G16-Análisis de capacidad"
- Incluye pruebas de estrés y documentación para dos escenarios distintos.
