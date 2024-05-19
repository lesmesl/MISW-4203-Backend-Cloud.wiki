# Entrega 5: Despliegue en PaaS - Migración de una Aplicación Web a una Plataforma PaaS en la Nube Pública

## Despliegue en Google Cloud Run

## Objetivosd de la Entrega 5

1. **Conocer las Consideraciones Técnicas**: Identificamos las consideraciones técnicas para desplegar una aplicación web sobre la infraestructura de Google Cloud Run.
2. **Estrategias de Proveedores PaaS**: Estudiamos las estrategias utilizadas por Google Cloud Run para desplegar código e iniciar servidores web y workers.
3. **Sistema de Mensajes Escalable**: Empleamos Cloud Pub/Sub para implementar un sistema escalable de paso de mensajes entre el servidor web y los workers.
4. **Bases de Datos y Almacenamiento**: Utilizamos Cloud SQL para la gestión de bases de datos y Cloud Storage para el almacenamiento de objetos.
5. **Pruebas de Estrés**: Ejecutamos pruebas de estrés para evaluar el desempeño de la aplicación y sus procesos batch.




## Entregables



## Documentación - Arquitectura de la Aplicación

en la pagina de la wiki  "E5-Arquitectura de la aplicación" se describe la arquitectura refinada, los resultados de las pruebas de estrés, y consideraciones adicionales para escalar la aplicación web. Incluye las modificaciones necesarias para admitir más clientes y tareas procesadas, y las limitaciones del desarrollo realizado.

## Recomendaciones y Consideraciones

- **Despliegue Incremental**: Se sugirió realizar la configuración de servicios y modificaciones de manera incremental.
- **Gestión de Costos**: Se recomendó detener los recursos en Google Cloud Run cuando no se utilicen para evitar costos adicionales.
- **Manejo de Credenciales**: Se utilizó variables de entorno para gestionar credenciales de GCP, evitando almacenarlas en texto plano en el código fuente.
- **Almacenamiento y Monitoreo**: Se configuraron alarmas de consumo y presupuestos para monitorear el uso de la cuenta de GCP.

## Modelo de Despliegue en PaaS

Para implementar el modelo en Google Cloud Run y GCP, se realizaron las siguientes actividades:

1. **Configuración y Despliegue de la Capa Web**: Configuramos y desplegamos la capa web en Google Cloud Run.
2. **Configuración y Despliegue de la Capa Worker**: Configuramos y desplegamos la capa worker en Google Cloud Run.
3. **Configuración de Servicio de Almacenamiento SQL**: Implementamos un servicio de almacenamiento SQL en GCP para gestionar la base de datos de la aplicación web.
4. **Configuración de Servicio de Mensajería**: Configuramos Cloud Pub/Sub para el sistema de comunicación entre servidores web y workers.
5. **Configuración de Cloud Storage**: Configuramos Cloud Storage para almacenar los videos originales y procesados.
6. **Satisfacción de Requerimientos Funcionales**: Aseguramos que la aplicación cumple con todos los requerimientos funcionales estipulados.

## Análisis de Capacidad

Consulte la pagina de la wiki  "E5-Análisis de capacidad" para conocer la especificación completa del análisis de capacidad realizado a la aplicación.

