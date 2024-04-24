# Entrega 4: Escalabilidad en el Backend - Diseño e Implementación de una Aplicación Web Escalable en la Nube Pública 



## Objetivos de la Entrega 4
Esta entrega, se centró en mejorar la escalabilidad del backend de la aplicación web de la International FPV Drone Racing League (IDRL) implementada en la nube pública. Nuestro objetivo principal fue asegurar que la aplicación pueda manejar un aumento significativo en el tráfico y la carga de trabajo de manera eficiente sin intervención manual.



## Implementación de Autoscaling y Balanceadores de Carga

### Configuración de Autoscaling

Se implementa políticas de autoscaling para los servidores web y workers. Estas políticas permiten que la infraestructura de la aplicación se ajuste automáticamente basada en la carga de trabajo actual, asegurando que los recursos estén disponibles cuando sean necesarios sin incurrir en costos excesivos.
### Utilización de Balanceadores de Carga

Se configura un balanceador de carga para distribuir las peticiones entrantes entre los múltiples servidores web. Esta estrategia mejora la disponibilidad y la resistencia de la aplicación al evitar puntos únicos de fallo y distribuir la carga de manera uniforme.

## Integración de Cloud Pub/Sub

Se introdujo Cloud Pub/Sub para facilitar la comunicación asincrónica entre los servidores web y los workers. Este sistema de mensajería maneja eficazmente el paso de mensajes, lo que es crucial para operaciones que involucran procesamiento intensivo como la edición de videos en nuestro sistema.

## Documento de Arquitectura

En la pagina de la Wiki `E4-Arquitectura de la aplicación`, que detalla la arquitectura refinada, incluyendo todas las configuraciones y componentes implementados para la escalabilidad. 

* **Arquitectura de la Aplicación**
   * [Página Wiki E4- Arquitectura de la Aplicación]()
   * [E4 - Arquitectura de la Aplicación.pdf]()

## Análisis de Capacidad

* Se realizaron pruebas de estrés rigurosas tanto para los servidores web como para los workers para validar la capacidad de escalado de la aplicación. Estas pruebas ayudaron a identificar y resolver cuellos de botella, asegurando que la aplicación pueda sostener un alto nivel de rendimiento bajo condiciones de carga intensa.

* En la pagina de la WIki se registra nuestra documentación al proporcionar una evaluación detallada del rendimiento y la escalabilidad de la aplicación, basada en datos recogidos durante las pruebas.

  * **Análisis de Capacidad**
    * [Pagina Wiki E4 - Análisis de Capacidad]()
    * [E4 - Análisis de Capacidad.pdf]()



## Conclusiones

La implementación de autoscaling y balanceadores de carga ha sido fundamental para mejorar la escalabilidad y la eficiencia de la aplicación. La infraestructura en la nube ha demostrado ser flexible y robusta, capaz de adaptarse a las necesidades cambiantes de nuestra base de usuarios en crecimiento.


## Enlaces del Proyecto 







