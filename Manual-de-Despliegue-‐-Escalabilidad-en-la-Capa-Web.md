# Manual de Despliegue - Escalabilidad en la Capa Web

 Se gestionan y se mencionan los pasos necesarios para desplegar y escalar la capa web de nuestra aplicación en una infraestructura IaaS pública utilizando Google Cloud Platform (GCP). Se cubren desde la configuración inicial hasta la implementación de políticas de autoscaling y balanceadores de carga.

## Documentación a detalle del despliegue:
[Documento manual de despliegue GCP.pdf](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/15215395/Documento.manual.de.despliegue.GCP.pdf)


# Contexto general

## Configuración de la Infraestructura

### 1. Configuración de Compute Engine
**Actualizar las Instancias de VM**: Configura tres instancias de máquinas virtuales en GCP que servirán como servidores web.

### 2. Configuración de Cloud SQL

**Base de Datos**: Establece una instancia de Cloud SQL para manejar las bases de datos relacionales.

### 3. Configuración de Cloud Storage
**Buckets de Almacenamiento**: Crea un bucket en Cloud Storage para almacenar los videos de los usuarios.

## Autoscaling y Balanceo de Carga

### 1. Configuración del Autoscaling
**Autoscaling de Compute Engine**: Configura el autoscaling para las instancias de VM, basado en la CPU o la carga de red.

### 2. Configuración del Balanceador de Carga
**Balanceador de Carga**: Implementa un balanceador de carga para distribuir las solicitudes entre las instancias de VM.

## Pruebas y Verificación

- **Pruebas de Funcionamiento**: Verifica que la aplicación funciona correctamente en cada instancia.
- **Pruebas de Carga**: Utiliza herramientas como Apache Benchmark, JMeter o Locust para realizar pruebas de carga y asegurar que el autoscaling y el balanceo de carga funcionan como se espera.
Para más detalles de las pruebas consultar la siguiente documentación: [Test Análisis de Capacidad](https://github.com/lesmesl/MISW-4203-Backend-Cloud/wiki/Entrega-3:-An%C3%A1lisis-de-Capacidad): 

## Conclusión

Siguiendo estos pasos y consultando el código del Worker y API, puedes desplegar y escalar eficazmente la capa web de la aplicación en GCP, garantizando un rendimiento óptimo y una gestión eficiente de la carga.
