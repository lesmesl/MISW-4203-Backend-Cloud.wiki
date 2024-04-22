# Entrega 2 - Despliegue Básico en la Nube - Migración de la Aplicación Web a la Nube Pública en GCP

### Objetivos
* Conocer cómo se realiza el despliegue de aplicaciones web sobre servidores virtuales que son ejecutados en un proveedor IaaS público.
* Configurar máquinas virtuales (instancias) utilizando Compute Engine de GCP, con el fin de ejecutar una aplicación web tradicional en los servicios de la nube pública de Google.
* Configurar diferentes tipos de roles de procesamiento sobre un proveedor IaaS, específicamente los referentes a Web Server, Worker y File Server.
* Configurar y utilizar un servicio de base de datos auto-administrado por un proveedor IaaS público como es el caso del servicio Cloud SQL disponible en GCP


### Preparación 
Analizamos documentación técnica y guías de implementación proporcionadas por GCP, específicamente para los servicios de Compute Engine y Cloud SQL, para garantizar una configuración óptima y adecuada de nuestra infraestructura en la nube.

### Actividades: 
* [Actividades requeridas para la migración inicial de la aplicación](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/15056679/Migrando.Proyecto.a.GCP.pdf)
* [Video de Presentación Migración a GCP y cumplimiento de requerimientos](https://www.loom.com/share/450b37fd483f436c989ddeb7b741f849?sid=e89b60f6-928b-4302-a11d-c4e66d307e0a)
* [Presentación migración a GCP y cumplimiento de requerimientos](https://uniandes-miso.slack.com/archives/C06SW2NV3TN/p1713750031976619)
* [Documentación del API](https://www.postman.com/speeding-sunset-217733/workspace/public-idrl-api-uniandes/request/5831053-6dffd3de-621a-4b7d-8412-abee0b6061e2)

* [Documento de escenarios y resultados de las pruebas de estrés](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-2:-An%C3%A1lisis-de-capacidad)
      * Página Wiki E1- Arquitectura de la Aplicación]()
      * E2-Arquitectura de la aplicación]()
* Documento de la arquitectura de la aplicación
      * Página Wiki E1- Arquitectura de la Aplicación]()
      * [E2-Arquitectura de la aplicación](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/22087913/6e1475a1-95b5-46d9-82fb-88ae11dfc438)


Otras actividades: 
* Aplicación desplegada y en ejecución sobre GCP.
* Documentación de la aplicación, con el conjunto de instrucciones necesarias para su ejecución
* Release del código fuente en el repositorio del grupo en GitHub
* Documentación en GitHub

### Documentación - Arquitectura de la Aplicación
"E2-Arquitectura de la aplicación", donde detallamos la arquitectura implementada, analizamos los resultados de las pruebas de estrés y discutimos las estrategias para escalar la aplicación. Este documento también aborda las limitaciones encontradas durante el desarrollo y despliegue.

### Detalles del Modelo de Despliegue en la Nube
- **Compute Engine**: Desplegamos instancias dedicadas para el servidor web, el worker y el almacenamiento NFS, seleccionando configuraciones de hardware que equilibran costo y rendimiento.
- **Cloud SQL**: Configuramos una base de datos en Cloud SQL, seleccionando un plan de desarrollo para minimizar los costos durante las fases iniciales y pruebas.

### Proceso de Implementación
1. **Configuración de Instancias**: Establecimos tres instancias de cómputo separadas para el servidor web, el worker y el almacenamiento de archivos (NFS), configurando cada una con las dependencias necesarias y optimizando las configuraciones de red y seguridad.
2. **Integración con Cloud SQL**: Modificamos la configuración de nuestro servidor web y worker para integrarse con la base de datos en Cloud SQL, garantizando una transición fluida de los datos transaccionales a la gestión en la nube.
3. **Validación de Funcionalidades**: Verificamos que la aplicación web cumpliera exhaustivamente con todos los requisitos funcionales estipulados, realizando pruebas de integración y aceptación.

### Análisis de Capacidad
Realizamos un análisis meticuloso de capacidad, empleando dos escenarios de prueba distintos para evaluar la robustez y escalabilidad de la aplicación en la nube. Documentamos estos análisis en el informe "E2-Análisis de capacidad".

### Conclusión
La aplicación se desempeña ahora de manera eficiente y confiable en la infraestructura de GCP, cumpliendo con todos los requisitos funcionales y operando dentro de los límites de costos previstos. La experiencia acumulada y los resultados obtenidos demuestran nuestra capacidad para diseñar, implementar y gestionar aplicaciones en entornos de nube, estableciendo un modelo sólido para futuras escalas y mejoras.
