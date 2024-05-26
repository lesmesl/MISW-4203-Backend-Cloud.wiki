# Entrega 5: Despliegue en PaaS - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública

## Despliegue en Google Cloud Run

## Objetivos de la Entrega 5

1. **Conocer las Consideraciones Técnicas**: Identificamos las consideraciones técnicas para desplegar una aplicación web sobre la infraestructura de Google Cloud Run.
2. **Estrategias de Proveedores PaaS**: Estudiamos las estrategias utilizadas por Google Cloud Run para desplegar código e iniciar servidores web y workers.
3. **Sistema de Mensajes Escalable**: Empleamos Cloud Pub/Sub para implementar un sistema escalable de paso de mensajes entre el servidor web y los workers.
4. **Bases de Datos y Almacenamiento**: Utilizamos Cloud SQL para la gestión de bases de datos y Cloud Storage para el almacenamiento de objetos.
5. **Pruebas de Estrés**: Ejecutamos pruebas de estrés para evaluar el desempeño de la aplicación y sus procesos batch.

## Recomendaciones y Consideraciones

- **Despliegue Incremental**: Se sugirió realizar la configuración de servicios y modificaciones de manera incremental.
- **Gestión de Costos**: Se recomendó detener los recursos en Google Cloud Run cuando no se utilicen para evitar costos adicionales.
- **Manejo de Credenciales**: Se utilizó variables de entorno para gestionar credenciales de GCP, evitando almacenarlas en texto plano en el código fuente.
- **Almacenamiento y Monitoreo**: Se configuraron alarmas de consumo y presupuestos para monitorear el uso de la cuenta de GCP.

## Actividades Requeridas 

### Modelo de Despliegue en PaaS

Para implementar el modelo en Google Cloud Run y GCP, se realizaron las siguientes actividades:

1. **Configurar y desplegar la capa web en Google Cloud Run.**: Se configura y desplega la capa web en Google Cloud Run.
2. **Configurar y desplegar la capa worker en Google Cloud Run.**: Se Configura y desplega la capa worker en Google Cloud Run.
3. **Configurar un servicio de almacenamiento SQL en GCP**: Se implementa un servicio de almacenamiento SQL en GCP para gestionar la base de datos de la aplicación web. Se llevan a cabo los cambios necesarios en la aplicación web y el worker para que todos los datos se guarden en el sistema de base de datos SQL utilizado. 
4. **Configurar un servicio de mensajería en GCP**: Se configuramos Cloud Pub/Sub para el sistema de comunicación entre servidores web y workers. Se efectúan los ajustes requeridos para que el servidor web coloque las solicitudes para procesar nuevos videos en una Cloud Pub/Sub y el worker extraiga los archivos de ella.
5. **Configurar el servicio de almacenamiento de objetos (Cloud Storage) en GCP: Se configuramos Cloud Storage para almacenar los videos originales y procesados. 
6. **La aplicación web satisface la totalidad de los requerimientos funcionales**: Aseguramos que la aplicación cumple con todos los requerimientos funcionales estipulados. 

### Entregables
* **Modelo de Despliegue - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública**
  * **Actividades requeridas para Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública**
    * [**Pagina de la wiki Entrega 5: Despliegue en PaaS ‐ Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-5:-Despliegue-en-PaaS-%E2%80%90-Migraci%C3%B3n-de-una-Aplicaci%C3%B3n-Web-a-una-Plataforma-PaaS-en-la-Nube-P%C3%BAblica)
    * [**Release API Entrega 5**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/releases/tag/v5.0) 
    * [**Workspace de Colecciones Postman: IDRL API**](https://www.postman.com/speeding-sunset-217733/workspace/public-idrl-api-uniandes/collection/5831053-9e42e5ab-53d2-4fc6-9081-d4d3a481e191)
    * [**Documento PDF Manual Despliegue - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública Entrega 5**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/15444574/Manual.de.despliegue.semana.8.pdf) 
    * **Video Entrega 5 - Sustentación**
      * [**Video Entrega 5 - Sustentación - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública - Parte 1**](https://uniandes-my.sharepoint.com/:v:/g/personal/c_lesmesl_uniandes_edu_co/EXlqqxFtbHRCsMGZdqPWSo4BJfmf5ziyFSFOAn-srFxeZw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=IXzSf8)
      * [**Video Entrega 5 - Sustentación - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública - Parte 2**](https://uniandes-my.sharepoint.com/:v:/g/personal/c_lesmesl_uniandes_edu_co/ETE_LYmA4iVImS-BOUaC0vQBl7lqfpdb54nsHaeE3xQF9w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=lGdM1E)

## Arquitectura de la Aplicación

En la pagina de la wiki  ["E5-Arquitectura de la aplicación"](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-5:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL)) se describe la arquitectura refinada, los resultados de las pruebas de estrés, y consideraciones adicionales para escalar la aplicación web a Google Cloud Run. Incluye las modificaciones necesarias para admitir más clientes y tareas procesadas, y las limitaciones del desarrollo realizado.

* **Arquitectura de la Aplicación**
    * [**Página Wiki Entrega 5- Arquitectura de la Aplicación**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-5:-Arquitectura-de-la-Aplicaci%C3%B3n:-International-FPV-Drone-Racing-League-(IDRL))
    * [**Diagrama de Despliegue - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/e0a7eed8-2cba-41ba-a07f-763dbcec9874)
    * [**Video Entrega 5 - Arquitectura de la Aplicación**](https://uniandes-my.sharepoint.com/:v:/g/personal/c_lesmesl_uniandes_edu_co/EXlqqxFtbHRCsMGZdqPWSo4BJfmf5ziyFSFOAn-srFxeZw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=IXzSf8)

## Análisis de Capacidad

En la pagina de la wiki  ["E5-Análisis de capacidad"](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-5:-An%C3%A1lisis-de-Capacidad-%E2%80%90-Despliegue-en-PaaS-%E2%80%90-Migraci%C3%B3n-de-una-Aplicaci%C3%B3n-Web-a-una-Plataforma-PaaS-en-la-Nube-P%C3%BAblica) se documentan las especificaciones del análisis de capacidad realizado a la aplicación desplegada en Google Cloud Run.

* **Ejecución pruebas de estrés sobre el modelo de despliegue Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública Semana 7-8**
     * [**Pagina Wiki Entrega 5 - Análisis de Capacidad**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-5:-An%C3%A1lisis-de-Capacidad-%E2%80%90-Despliegue-en-PaaS-%E2%80%90-Migraci%C3%B3n-de-una-Aplicaci%C3%B3n-Web-a-una-Plataforma-PaaS-en-la-Nube-P%C3%BAblica)
     * **Video de Pruebas Escenario 2 - Entrega 5**
       * [**Escenario 1 - Experimento 1**](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/Edpk9aELc3tJoQwkiowwt9kBE1TchKpps1dWEzhsa898fA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=bbvS77)
       * [**Escenario 1 - Experimento 2**](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EbXa9LwkO5tAgBZV-9KgZJsBq-QPkP45J8R4HRd4_RugKQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=sXecyX)
       * [**Escenario 1 - Experimento 3**](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/Ef1lvovpLUBCmB2H_eb52bkBrTxPQonXg5tJxHQTuT1JgQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=4vOVgC)
     * **Video de Pruebas Escenario 2 - Entrega 5**
       * [**Escenario 2 - Experimento 1**](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/EXn3RQzcnhROia_5nzX3fMgBPZs-XPkhyL4QcBNo5Sy87Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=ityARm)
       * [**Escenario 2 - Experimento 2**](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/Ea0nbFCHCgdCrNfozYBqPZ4Bj0m3o2fGJK83eP6o0DwwDw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=DOEyed)
       * [**Escenario 2 - Experimento 3**](https://uniandes-my.sharepoint.com/:v:/g/personal/p_buitragom_uniandes_edu_co/Edpk9aELc3tJoQwkiowwt9kBE1TchKpps1dWEzhsa898fA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=FiReiY)
