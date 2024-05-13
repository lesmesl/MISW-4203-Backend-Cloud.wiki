# Arquitectura - Caso De Estudio En La Nube Pública Con Alta Disponibilidad


## Grupo 16
- Anderson Rodriguez
- Camilo Lesmes
- Pedro Buitrago
- Irina Sinning

### Computación en la Nube: Fundamentos y Arquitectura
**Maestría en Ingeniería de Software**

### Documento PDF de Arquitectura e Imagen 
* [**Arquitectura - Caso De Estudio En La Nube Pública Con Alta Disponibilidad - Grupo 16.pdf**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/files/15288912/Arquitectura.-.Caso.De.Estudio.En.La.Nube.Publica.Con.Alta.Disponibilidad.-.Grupo.16.pdf)
* [**Diagrama Despliegue Alta Disponibilidad**](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/002ce05e-38f7-4548-9504-db6ccb3d988d)
* [**Video de Sustentación Alta Disponibilidad**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/EcapS9g4EsZBru2Tv6V7fxoBflga1R7oC7E28CgYN6e8uQ?e=HU7RuB)

## Tabla de Contenido
1. [Descripción y Contexto del Escenario de Caso de Estudio](#descripción-y-contexto-del-escenario-de-caso-de-estudio)
2. [Arquitectura Inicial de la Institución/Despliegue en Infraestructura Local](#arquitectura-inicial-de-la-institucióndespliegue-en-infraestructura-local)
3. [Arquitectura de la Institución con Despliegue Sin Alta Disponibilidad](#arquitectura-de-la-institución-con-despliegue-sin-alta-disponibilidad)
4. [Diseño de Arquitectura Con Alta Disponibilidad](#diseño-de-arquitectura-con-alta-disponibilidad)
5. [Servicios de GCP a Utilizar](#servicios-de-gcp-a-utilizar)
6. [Propuesta de arquitectura para garantizar la alta disponibilidad en el entorno de producción](#propuesta-de-arquitectura-para-garantizar-la-alta-disponibilidad-en-el-entorno-de-producción)
7. [Diagrama de Despliegue Con Alta Disponibilidad](#diagrama-de-despliegue-con-alta-disponibilidad)
8. [Servicios de la nube pública la institución tiene control y puede tomar medidas para ofrecer alta disponibilidad](#servicios-de-la-nube-pública-la-institución-tiene-control-y-puede-tomar-medidas-para-ofrecer-alta-disponibilidad)
9. [Servicios de la nube pública con alta disponibilidad incluidos por defecto y mecanismos que emplean de la nube pública para garantizar la alta disponibilidad](#servicios-de-la-nube-pública-con-alta-disponibilidad-incluidos-por-defecto-y-mecanismos-que-emplean-de-la-nube-pública-para-garantizar-la-alta-disponibilidad)
10. [Condiciones de Diseño](#condiciones-de-diseño)
11. [Suposiciones](#suposiciones)
12. [En el diseño de la arquitectura se refleja los elementos asociados a la ubicación de los recursos como regiones, zonas de disponibilidad.](#en-el-diseño-de-la-arquitectura-se-refleja-los-elementos-asociados-a-la-ubicación-de-los-recursos-como-regiones-zonas-de-disponibilidad)
13. [Costos Estimados De La Operación De La Arquitectura Propuesta.](#costos-estimados-de-la-operación-de-la-arquitectura-propuesta)
14. [Costos Totales de la Arquitectura Propuesta.](#costos-totales-de-la-arquitectura-propuesta)

## Objetivo
Modificar una arquitectura de solución para lograr un esquema con alta disponibilidad.

## Descripción y Contexto del Escenario de Caso de Estudio
Una institución universitaria enfrenta la necesidad urgente de desplegar el sistema de gestión de aprendizaje Moodle para apoyar la enseñanza en línea de 25,000 estudiantes, con requerimientos de hasta 1,500 usuarios concurrentes. Las limitaciones de la infraestructura actual permiten soportar solo 75 usuarios concurrentes, lo cual es insuficiente para las demandas previstas. El proyecto requiere una solución escalable en la nube que esté operativa en un plazo de 15 días.
Adicionalmente la institución requiere que la arquitectura soporte la capacidad de manejar miles de usuarios concurrentes para Moodle. Esto implica un esquema de alta disponibilidad y balanceo de carga en la infraestructura en la nube. El despliegue actual, centralizado en un solo servidor y sin replicación, representa un riesgo, ya que cualquier falla en la infraestructura podría afectar a la totalidad de los usuarios. Por lo tanto, se deberá modificar la arquitectura para mejorar la disponibilidad de la solución utilizando múltiples zonas de disponibilidad.

## Requerimientos
Moodle es un sistema de gestión de aprendizaje que requiere una infraestructura robusta y escalable. Para este caso de estudio, los requisitos clave incluyen:
- Soporte para 1,500 usuarios concurrentes.
- Capacidad para gestionar un total de 25,000 estudiantes.
- Implementación del stack LAMP (Linux, Apache, MySQL, PHP).
- Múltiples servidores web para escalar.
- Un sistema de archivos compartido (Ej. Mount con NFS) que debe ser compartido entre los múltiples servidores web para almacenar archivos estáticos (js, css, jpg, etc.) y los archivos de los plugins instalados. Es decir, cada servidor web debe acceder a este sistema de archivos como si estuviera en su disco duro local.
- Base de datos relacional MySQL.
- Manejo de datos de sesión de la aplicación en sistemas como memcached/Redis.
- Manejo de datos de sesión de usuarios en sistemas como memcached/Redis.
- Ejecución de procesos periódicos (crons) para el envío de email en masa una vez al día.
- Almacenamiento de archivos dinámicos subidos por los usuarios finales.
- Implementar un esquema de despliegue autoescalable y altamente disponible.
- Usar servicios de Google Cloud Platform (GCP) que permitan redundancia, replicación y balanceo de carga.
- Garantizar la persistencia y seguridad de los datos con bases de datos gestionadas y almacenamiento duradero.

## Objetivos de Negocio
- Asegurar la disponibilidad continua del sistema para evitar interrupciones que afecten la imagen institucional y posibles repercusiones legales.
- Implementar una solución que ajuste los recursos utilizados a la demanda real para optimizar los costos operacionales.
- Ofrecer una plataforma que funcione eficientemente bajo alta demanda para satisfacer y superar las expectativas de los estudiantes y el personal académico.
- Proporcionar una plataforma Moodle que sea accesible de forma continua para todos los estudiantes.
- Asegurar un rendimiento óptimo para mejorar la experiencia del usuario.
- Reducir el impacto financiero de interrupciones no planificadas.

## Funciones Técnicas Clave
- **Implementación del Stack LAMP (Linux, Apache, MySQL, PHP):** Se configura el Stack LAMP en cada servidor para proporcionar el entorno operativo necesario para Moodle. Este stack incluye Linux como sistema operativo, Apache como servidor web, MySQL para la gestión de la base de datos, y PHP como lenguaje de programación, asegurando así la compatibilidad y eficiencia del sistema.
- **Escalabilidad mediante Múltiples Servidores Web:** Se establece múltiples servidores web para facilitar el escalado horizontal del sistema. Esta configuración permite manejar incrementos en el tráfico de usuario y distribuir la carga de manera eficaz, mejorando la disponibilidad y el rendimiento del sistema de gestión de aprendizaje.
- **Integración de un Sistema de Archivos Compartido:** Se implementa un sistema de archivos compartido, utilizando NFS, entre los servidores web. Este sistema almacena archivos estáticos y de plugins, permitiendo que cada servidor web acceda a estos recursos como si estuvieran en su disco duro local, lo cual optimiza el rendimiento y la gestión de recursos.
- **Gestión de la Base de Datos con MySQL:** Se gestiona MySQL para administrar todos los datos relacionados con Moodle. Esta solución de base de datos relacional es elegida por su robustez y capacidad para manejar grandes volúmenes de datos de manera eficiente, lo que es crucial para el rendimiento general del sistema.
- **Optimización del Rendimiento con Memcached/Redis para Datos de Sesión:** Se mejora la experiencia del usuario y el rendimiento del sistema mediante la implementación de Memcached o Redis para el manejo de datos de sesión de la aplicación y de los usuarios. Estos sistemas de gestión de datos en memoria permiten accesos más rápidos y reducen la carga en la base de datos principal.
- **Manejo de Datos de Sesión de Usuarios en Sistemas como Memcached/Redis:** Se establece el manejo de datos de sesión de la aplicación similar al anterior y los datos de sesión de los usuarios también se manejan a través de sistemas como Memcached o Redis para una recuperación rápida y eficiente.
- **Automatización de Tareas con Procesos Periódicos (Crons):** Se configura los procesos cron para realizar el envío de emails en masa y otras tareas programadas esenciales para la operación de Moodle. Estos procesos son fundamentales para mantener una comunicación eficaz y regular con los estudiantes y el personal académico.
- **Almacenamiento Seguro para Archivos Dinámicos Subidos por los Usuarios:** Se provee la posibilidad de soluciones de almacenamiento diseñadas para manejar de forma segura y eficiente los archivos subidos por los usuarios. Este aspecto es vital para garantizar la integridad y disponibilidad de los recursos educativos y otros documentos importantes.
- **Bases de datos gestionadas y replicadas en Cloud SQL:** Se utilizan bases de datos gestionadas en Cloud SQL, que no solo facilitan la administración automática de tareas como parches y copias de seguridad, sino que también permiten la replicación en múltiples zonas. Esta replicación asegura una alta disponibilidad y resistencia contra fallos, crucial para mantener la continuidad y el acceso constante a los datos críticos del sistema.
- **Instancias de Compute Engine en múltiples zonas de disponibilidad:** Para maximizar la fiabilidad y la escalabilidad del sistema, se despliegan instancias de Compute Engine en varias zonas de disponibilidad. Esta estrategia de distribución geográfica ayuda a mitigar los riesgos asociados a fallos de zona y permite una mejor distribución del tráfico, garantizando así un rendimiento óptimo y una mejor experiencia de usuario final.
- **Almacenamiento persistente en Cloud Storage:** Se implementa Cloud Storage para el almacenamiento persistente de archivos, asegurando la durabilidad y la disponibilidad de los datos. Esta solución de almacenamiento es ideal para guardar grandes volúmenes de datos educativos y recursos multimedia, ofreciendo acceso eficiente y seguro, además de integrarse perfectamente con el resto de la infraestructura en la nube.

## Arquitectura Inicial de la Institución/Despliegue en Infraestructura local
**Vista Despliegue Inicial (Entregada al inicio del Caso)**
* ![image](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/6edf86b8-797c-4331-8c36-ba350cf04d74)


La implementación inicial se llevó a cabo en un solo servidor que albergaba una variedad de componentes y aplicaciones esenciales, entre ellos:
- Sistema de archivos.
- Sistema de gestión de base de datos.
- Administración del cache universal de Moodle.
- Administración de sesiones de Moodle.
- Administración del servidor de aplicaciones.
- Administración de tareas cron periódicas.
- Funcionalidades para el envío de correos electrónicos.
- Gestión de la entrega de archivos dinámicos subidos por los usuarios.

Durante las pruebas de estrés específicas, establecieron que la infraestructura actual solo puede manejar aproximadamente 75 usuarios concurrentes en un servidor equipado con 4 núcleos de procesamiento y 16 GB de RAM. Al exceder este número de usuarios, el tiempo de respuesta de la aplicación aumento significativamente, llevando a un colapso del sistema y comprometiendo su disponibilidad. Debido a estas limitaciones y la necesidad de tener el sistema operativo en 15 días, el equipo decidió migrar y desplegar la aplicación en los servicios de AWS para asegurar la capacidad de manejar 1,500 usuarios concurrentes y evitar potenciales repercusiones negativas para la reputación de la institución y riesgos de litigios.


## Arquitectura de la Institución con Despliegue Sin Alta Disponibilidad

* ![image](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/10acbbee-d342-4124-8d00-b14052e62850)

En la última entrega sobre el diseño arquitectónico de Moodle en Google Cloud Platform (GCP), se detalló un esquema de despliegue autoescalable. Se configuró la arquitectura en la zona de disponibilidad "us-east1-a" para concentrar recursos y simplificar la gestión. Se implementaron servicios como Google Compute Engine para instancias con autoscaling, Cloud SQL para bases de datos relacionales, y Cloud Load Balancing para equilibrar la carga entre múltiples instancias, optimizando el rendimiento. Se utilizaron NFS Filestore, Cloud Storage y Redis MemoryStore para gestionar el almacenamiento y la caché, mientras que Cloud Functions, Cloud Scheduler y Cloud Pub/Sub automatizan tareas y cron jobs.

La arquitectura priorizaba la escalabilidad y seguridad con el uso de Cloud IAM, Cloud DNS y medidas de firewall, asegurando control de acceso, autenticación, y distribución de solicitudes de usuario. Cloud Logging y Cloud Monitoring brindan supervisión en tiempo real para todos los componentes. Aunque la arquitectura está concentrada en una única zona geográfica para reducir costos y optimizar la gestión, está diseñada para manejar hasta 1,500 usuarios concurrentes de forma eficiente, brindando un entorno robusto y efectivo para la implementación de Moodle.

## Diseño de Arquitectura Con Alta Disponibilidad
En respuesta a la necesidad de garantizar un esquema de alta disponibilidad para el despliegue de Moodle, el equipo ha diseñado y documentado una arquitectura de solución optimizada para la infraestructura de Google Cloud Platform (GCP). La arquitectura es capaz de soportar 1,500 usuarios concurrentes y 25,000 estudiantes para los próximos cursos.

El objetivo fue rediseñar la arquitectura de la aplicación Moodle para que sea capaz de ofrecer una experiencia continua, minimizando los tiempos de inactividad y asegurando la disponibilidad de la plataforma. Esto se logra implementando un esquema autoescalable y redundante utilizando múltiples zonas de disponibilidad.

El despliegue anterior estaba centralizado en un único servidor, con la aplicación Moodle y la base de datos alojadas en el mismo. Esto significaba un único punto de falla, sin redundancia ni replicación de datos.

La nueva arquitectura utiliza una combinación de servicios de GCP que permiten escalabilidad automática, alta disponibilidad, redundancia, y un esquema de monitoreo robusto.

## Servicios de GCP a Utilizar
- **Cloud Load Balancing/Balanceador de Carga Global:** Distribuyen el tráfico entrante a través de múltiples instancias en diferentes zonas de disponibilidad. Configuramos balanceadores de carga globales para distribuir el tráfico de los usuarios entre múltiples instancias de Compute Engine. Esto permite que cada solicitud se dirija a la instancia más adecuada, distribuyendo de manera eficiente la carga de trabajo y proporcionando redundancia en caso de fallo en una zona de disponibilidad.
- **Grupos de Instancias Administrados:** Desplegamos grupos de instancias administrados para gestionar las máquinas virtuales que ejecutan Moodle. Estos grupos están configurados para autoescalar, asegurando que las instancias se ajusten a la carga de usuarios. Cuando la demanda aumenta, el grupo crea instancias adicionales, y cuando disminuye, las reduce para minimizar costos.
- **Instancias de Compute Engine:** Gestionadas por grupos de instancias administrados que autoescalan según la carga de tráfico. Diseñamos las instancias de Compute Engine para que estén distribuidas en múltiples zonas de disponibilidad, asegurando que la aplicación siga operativa, aunque una zona falle. Estas instancias están optimizadas para proporcionar un equilibrio entre recursos de CPU y memoria, adaptándose a las necesidades específicas de Moodle.
- **Cloud SQL con Replicación Multi-Zonal:** Implementamos Cloud SQL con una configuración de replicación entre zonas para mantener la integridad de los datos y evitar puntos únicos de fallo. Si la instancia principal se ve afectada, las réplicas secundarias asumen el rol principal, garantizando así un acceso continuo.
- **Cloud Storage:** Almacenamiento duradero para archivos multimedia y contenido estático de Moodle. Configuramos Cloud Storage como almacenamiento duradero para archivos multimedia y contenido estático. Su naturaleza escalable y replicada proporciona un espacio de almacenamiento seguro que mantiene el acceso ininterrumpido a los recursos necesarios.
- **Cloud Pub/Sub:** Usamos Cloud Pub/Sub para la mensajería asíncrona entre microservicios. Esto garantiza que las operaciones críticas se completen, incluso si hay interrupciones temporales en los componentes individuales. En este modelo propuesto, maneja comunicaciones asíncronas para tareas como la ejecución de procesos cron y
- **Cloud Spanner:** Para aplicaciones que requieren una base de datos distribuida globalmente, integramos Cloud Spanner como una base de datos SQL completamente gestionada que combina la consistencia con escalabilidad horizontal, proporcionando redundancia en diferentes zonas de disponibilidad.
- **Cloud Functions:** Usamos Cloud Functions para procesar operaciones sin servidores, permitiendo ejecutar funciones en respuesta a eventos específicos y escalar automáticamente con el volumen de peticiones. gestionando tareas automatizadas como el envío de notificaciones por correo electrónico. gestionando tareas automatizadas como el envío de notificaciones por correo electrónico.
- **Cloud CDN:** Integramos Cloud CDN para mejorar el rendimiento y la disponibilidad de contenido estático a través de una red global de puntos de presencia. Esto minimiza la latencia al almacenar en caché los recursos más utilizados.
- **Cloud IAM (Identity and Access Management):** Configuramos IAM para manejar cuidadosamente quién tiene acceso a qué recursos en la nube, asegurando que solo personal autorizado pueda realizar cambios en la configuración y acceso a datos sensibles.
- **NFS Filestore:** Ofrece un sistema de archivos compartido para almacenar archivos estáticos y de plugins de Moodle accesibles por todas las instancias de servidores.
- **Redis-MemCache y Redis-Session MemoryStore:** Implementación de Redis a través de Google Memorystore. Gestiona la caché de datos y las sesiones de usuario, crucial para mejorar el rendimiento y la escalabilidad de la aplicación.
- **Cloud Scheduler:** Programa tareas recurrentes que son necesarias para la operación y mantenimiento de Moodle. En este caso, para manejar la ejecución de tareas cron, como los envíos de correos electrónicos programados y otras tareas que apoyen el proceso de automatización.
- **Cloud DNS:** Gestiona la resolución de nombres de dominio para dirigir correctamente las solicitudes de los usuarios.
- **Cloud Logging:** Recopila y analiza logs de todos los servicios y componentes en la arquitectura, proporcionando insights cruciales para el monitoreo del rendimiento.
- **Cloud Monitoring:** Supervisa el rendimiento de todos los servicios y componentes utilizados en la arquitectura. Este servicio es fundamental para obtener métricas en tiempo real sobre la utilización de recursos.

## Propuesta de arquitectura para garantizar la alta disponibilidad en el entorno de producción
La arquitectura utiliza una combinación de servicios de GCP que permiten escalabilidad automática, alta disponibilidad y redundancia en múltiples zonas de disponibilidad dentro de la misma región (us-central1). Esto se logra mediante:
Implementamos un balanceador de carga global para distribuir el tráfico entrante de manera uniforme entre instancias ubicadas en diversas zonas de disponibilidad. Esta estrategia asegura una distribución eficiente del tráfico, reduciendo así la carga sobre servidores individuales y minimizando el impacto de posibles fallos en cualquier zona específica. Este enfoque proporciona una base sólida para manejar picos imprevistos de tráfico y asegurar una respuesta consistente al usuario final.

Configuramos grupos de instancias en las zonas us-central1-a, us-central1-b, us-central1-c. Estos grupos están equipados con capacidades de autoescalado, lo que permite ajustar dinámicamente el número de instancias activas en respuesta a la carga de trabajo real. Esta capacidad no solo optimiza el uso de recursos, sino que también garantiza que siempre existan suficientes instancias activas para manejar las solicitudes entrantes sin retrasos.

Implementamos Cloud SQL con una configuración de replicación multi-zonal, con una instancia principal en la zona us-central1-a y réplicas en us-central1-b y us-central1-c y una primaria us-central1-f para la gestión de los datos. En caso de una falla en la instancia principal, una de las réplicas puede promoverse automáticamente para tomar el papel de instancia principal, garantizando así una continuidad ininterrumpida del servicio y protección contra pérdidas de datos.

Utilizamos Cloud Storage para el almacenamiento seguro y duradero de archivos multimedia y documentos que Moodle necesita, como material del curso, envíos de estudiantes y backups de datos. La configuración de Cloud Storage asegura que los datos están almacenados de forma segura y adecuada, lo que garantiza su disponibilidad incluso si una zona de datos enfrenta interrupciones. Esto es crítico para la integridad del material educativo y la información del usuario.

Adicionalmente, integramos servicios complementarios de GCP para reforzar la arquitectura como son Cloud CDN para acelerar la entrega de contenido estático a los usuarios, Cloud IAM para gestionar accesos y permisos de forma segura, Memorystore para caché de sesiones y datos frecuentemente accedidos, Cloud Spanner para reduciendo la carga en las bases de datos y otros que nos permiten proporcionar una plataforma disponible para el aprendizaje online.

## Diagrama de Despliegue Con Alta Disponibilidad
Para más detalle consulte en el Siguiente [**Link**](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EZNpvJTUHpxDmR4ugdMzJZQBzIJsBqZkSG-hPZMDCjSqJg?e=ZcYzFy)
* ![Diagrama Despliegue Alta Disponibilidad (7)](https://github.com/lesmesl/MISW-4203-Backend-Cloud/assets/142732610/ab1f4142-c6ce-4f6f-ace7-911d073be790)
La arquitectura de alta disponibilidad propuesta para el despliegue en Google Cloud Platform (GCP) integra componentes clave para optimizar la gestión y la escalabilidad de las solicitudes. El API Gateway funciona como punto de entrada, canalizando el tráfico hacia los servicios pertinentes, mientras que Cloud IAM se encarga de la autenticación y autorización, garantizando el acceso exclusivo a usuarios autorizados. El Balanceador de Carga Global distribuye las solicitudes de forma equitativa entre múltiples zonas de disponibilidad, mejorando así la fiabilidad y la respuesta del sistema.

Los Módulos Autoescalables, ubicados en las zonas us-central1-a, us-central1-b y us-central1-c, ajustan automáticamente su capacidad según la demanda, optimizando recursos y costos. La gestión de datos se centraliza en Cloud SQL, que soporta bases de datos MySQL replicadas en varias zonas para asegurar la disponibilidad y la resistencia de los datos. Además, Filestore (NFS) y Redis/MemCache Memorystore ofrecen soluciones de almacenamiento y caché de sesión distribuidos, mejorando el rendimiento y la velocidad de acceso.

También, Cloud Spanner añade robustez y coherencia a las transacciones en toda la plataforma. Cloud Storage gestiona el almacenamiento de archivos dinámicos y otros contenidos necesarios para la operación. La infraestructura también incluye servicios de mensajería y automatización como Cloud Pub/Sub, que facilita la comunicación asíncrona entre distintos componentes, y Cloud Functions junto con Cloud Scheduler, que automatizan tareas críticas y mejoran la eficiencia operacional.

Finalmente, los servicios de seguridad y monitoreo, como Cloud Firewall Rules, Cloud CDN, Cloud Logging y Cloud Monitoring, fortalecen la defensa contra ataques y optimizan tanto la entrega de contenido como el monitoreo de la plataforma. Esta arquitectura asegura que Moodle opere de manera continua y eficiente, adaptándose a las necesidades reales y manteniendo altos estándares de disponibilidad y seguridad.

## Servicios de la nube pública la institución tiene control y puede tomar medidas para ofrecer alta disponibilidad
La institución tiene la capacidad de controlar y ajustar configuraciones para garantizar la alta disponibilidad en los siguientes servicios:
- **Compute Engine y Grupos de Instancias Administrados:** Mediante la administración activa del autoescalado y la configuración de la distribución de instancias, la institución puede adaptar estos servicios a las variaciones en la demanda, asegurando una alta disponibilidad y un rendimiento óptimo.
- **Cloud SQL:** La configuración de replicación multi-zonal se gestiona directamente para mantener la disponibilidad y la resistencia del servicio de base de datos, lo que es crucial para operaciones continuas y seguras.
- **NFS Filestore y Redis:** La configuración de estos servicios se maneja para optimizar tanto el almacenamiento de archivos como la gestión de caché y sesiones. Estos ajustes son fundamentales para mejorar la velocidad de acceso y la experiencia del usuario final.

## Servicios de la nube pública con alta disponibilidad incluidos por defecto y mecanismos que emplean de la nube pública para garantizar la alta disponibilidad
Varios servicios de GCP ofrecen alta disponibilidad de forma inherente, utilizando mecanismos internos avanzados para asegurar operaciones continuas:
- **Cloud Load Balancing y Cloud CDN:** Estos servicios proporcionan una distribución inteligente del tráfico y del contenido a nivel global, asegurando que los recursos están siempre accesibles desde el punto más cercano al usuario, lo cual reduce la latencia y mejora la disponibilidad general.
- **Cloud Spanner y Cloud Storage:** Son ejemplos de servicios que manejan automáticamente la redundancia y la replicación de datos a través de múltiples ubicaciones geográficas, ofreciendo una plataforma altamente disponible y resistente a fallos sin necesidad de intervención manual significativa.
- **Cloud Pub/Sub y Cloud Functions:** Facilitan operaciones resilientes y sin servidor a través de la gestión automatizada de mensajes y ejecución de funciones basadas en eventos, asegurando que los procesos críticos continúen sin interrupción incluso en casos de fallo parcial del sistema.

## Condiciones de Diseño
* Configuramos Grupos de Instancias Administrados para las instancias de Compute Engine en varias zonas de disponibilidad (us-central1-a, us-central1-b, us-central1-c). Estas instancias están programadas para autoescalar basándose en métricas de carga, garantizando capacidad de respuesta frente a incrementos en la demanda y optimización de costos durante periodos de baja actividad.
* Balanceo de Carga: Implementamos Cloud Load Balancing para distribuir de manera uniforme las solicitudes entrantes entre todas las instancias disponibles en las distintas zonas. Este enfoque minimiza el riesgo de sobrecarga en cualquier servidor individual y mejora la experiencia del usuario final al reducir latencias y potenciales tiempos de inactividad.
* Mediante Cloud SQL con Replicación Multi-Zonal, y una zona primaria en us-central1-f aseguramos que la base de datos principal tenga réplicas en zonas alternativas. En caso de fallo de la instancia principal, una réplica puede asumir rápidamente, minimizando así el tiempo de interrupción y manteniendo la integridad de los datos.
* Utilizamos NFS Filestore para almacenar archivos estáticos y Redis-MemCache MemoryStore para la gestión de sesiones. Esto garantiza que los archivos y datos de sesión sean accesibles de manera rápida y confiable por todas las instancias de la aplicación, mejorando la velocidad de carga y la consistencia de la experiencia del usuario.
* Aplicamos reglas de Cloud Firewall en todas las instancias para proteger contra accesos no autorizados y ataques. Cloud IAM se configura cuidadosamente para asegurar que solo personal autorizado tenga acceso a configuraciones críticas.
* Cloud Pub/Sub y Cloud Functions: Garantizamos que se gestionen de forma automatizada, resiliente y disponible las tareas o eventos, para que los procesos críticos continúen funcionando sin interrupción. 

## Suposiciones
* Suponemos que la carga de usuarios sobre la plataforma Moodle será altamente variable, con picos significativos al inicio de nuevos cursos y durante exámenes. Esto justifica la necesidad de una infraestructura que pueda ajustarse rápidamente a cambios significativos en la demanda.
* Asumimos que la continuidad de las operaciones es crítica para la institución. Esto se refleja en nuestra adopción de servicios con alta disponibilidad por defecto y configuraciones que promueven la resiliencia, como la replicación multi-zonal para la base de datos y el almacenamiento redundante de archivos y sesiones.
* Consideramos que la seguridad de los datos de los estudiantes y la integridad del sistema son de suma importancia. Nuestra arquitectura está diseñada para cumplir con estándares de seguridad líderes en la industria, aplicando las mejores prácticas en cada capa del modelo.
* Asumimos la necesidad de un monitoreo constante y un mantenimiento proactivo para prevenir y responder rápidamente a cualquier incidente técnico. Utilizamos Cloud Monitoring y Cloud Logging para proporcionar visibilidad completa sobre el rendimiento del sistema y los posibles problemas de seguridad.

## En el diseño de la arquitectura se refleja los elementos asociados a la ubicación de los recursos como regiones, zonas de disponibilidad.
En el diseño de la arquitectura para Moodle en Google Cloud Platform, seleccionamos la región us-central1 para maximizar la disponibilidad y redundancia. Distribuimos los recursos clave, como Compute Engine y Cloud SQL, a través de tres zonas específicas: us-central1-a, us-central1-c, y us-central1-b. Esto asegura una carga equilibrada y una resistencia significativa contra fallos en zonas específicas.

Implementamos Cloud Load Balancing para manejar el tráfico entrante distribuyéndolo entre las zonas de disponibilidad, garantizando así un rendimiento óptimo y una alta disponibilidad. Además, configuramos servicios de almacenamiento y gestión de sesiones como NFS Filestore y Redis-MemCache MemoryStore en estas zonas para proporcionar acceso rápido y confiable a los datos en todo momento

Por otra parte, hemos integrado Cloud Spanner para brindar una solución de base de datos distribuida globalmente. Esta implementación asegura la coherencia de las transacciones y la replicación automática, proporcionando una baja latencia y una alta disponibilidad en todo el sistema. Cloud Spanner se seleccionó por su capacidad para manejar cargas de trabajo intensivas y su robustez en escenarios de múltiples regiones, reforzando así la integridad y la continuidad del servicio de datos.

Además, hemos establecido conexiones entre los distintos componentes y servicios mediante Cloud Pub/Sub para facilitar la comunicación asíncrona eficiente entre las operaciones de la plataforma. Este servicio de mensajería asegura que los eventos y datos se distribuyan rápidamente entre los servicios, mejorando la reactividad y escalabilidad del sistema. Cloud Storage se configura para proporcionar almacenamiento duradero y altamente disponible para los recursos multimedia y otros datos, distribuido a través de las zonas para garantizar un acceso rápido y resiliente en cualquier situación.

## Costos Estimados De La Operación De La Arquitectura Propuesta.
1. **Compute Engine**
   - **Configuración:** Instancias tipo n1-standard-2 con 2 vCPUs y 7.5 GB de RAM.
   - **Distribución:** 12 instancias distribuidas equitativamente entre las zonas us-central1-a, us-central1-b y us-central1-c.
   - **Operación:** Cada instancia opera continuamente (24/7).
   - **Costo por hora por instancia:** $0.095
   - **Costo mensual por zona:**
     - us-central1-a: 4 instancias x $0.095/hora x 730 horas = $277.40
     - us-central1-b: 4 instancias x $0.095/hora x 730 horas = $277.40
     - us-central1-c: 4 instancias x $0.095/hora x 730 horas = $277.40
   - **Costo anual por zona:**
     - us-central1-a: $277.40 x 12 = $3,328.80
     - us-central1-b: $277.40 x 12 = $3,328.80
     - us-central1-c: $277.40 x 12 = $3,328.80
   - **Total Anual para Compute Engine:** $9,986.40

2. **Cloud SQL**
   - **Configuración:** Una instancia principal y tres réplicas tipo db-n1-standard-2.
   - **Operación:** Continua para garantizar la disponibilidad y gestión eficiente de la base de datos.
   - **Costo por hora por instancia:** $0.2375
   - **Número de Instancias:** 4 (1 principal + 3 réplicas)
   - **Costo mensual total:** $0.2375/hora x 730 horas x 4 instancias = $693.50
   - **Costo anual total:** $693.50 x 12 meses = $8,322.00

3. **Cloud Storage**
   - **Configuración:** 1 TB de almacenamiento para datos y multimedia.
   - **Costo por GB por mes:** $0.020
   - **Costo mensual total:** 1000 GB x $0.020 = $20.00
   - **Costo anual total:** $20.00 x 12 = $240.00

4. **Cloud Load Balancing**
   - **Configuración:** Balanceo de carga para distribuir el tráfico de manera eficiente entre las instancias activas.
   - **Costo fijo mensual:** $18.00
   - **Costo por datos procesados mensualmente:** 500 GB x $0.008/GB = $4.00
   - **Costo mensual total:** $18.00 + $4.00 = $22.00
   - **Costo anual total:** $22.00 x 12 = $264.00

5. **Cloud Pub/Sub**
   - **Configuración:** Se procesan 1 millón de mensajes al mes para facilitar la comunicación asíncrona entre servicios.
   - **Costo por millón de mensajes:** $40.00
   - **Costo mensual total:** $40.00
   - **Costo anual total:** $40.00 x 12 = $480.00

6. **Memorystore (Redis)**
   - **Configuración:** 1 GB de capacidad para mejorar el rendimiento mediante caché de datos.
   - **Costo por hora:** $0.049
   - **Costo mensual total:** $0.049/hora x 730 horas = $35.77
   - **Costo anual total:** $35.77 x 12 = $429.24

7. **Costos Adicionales**
   - **Incluyen:** Egresos de red, configuraciones de firewalls y permisos de red.
   - **Estimación mensual:** $50.00
   - **Estimación anual:** $50.00 x 12 = $600.00

## Costos Totales de la Arquitectura Propuesta

| Servicio                | Costo Anual Total |
|-------------------------|-------------------|
| Compute Engine          | $9,986.40         |
| Cloud SQL               | $8,322.00         |
| Cloud Storage           | $240.00           |
| Cloud Load Balancing    | $264.00           |
| Cloud Pub/Sub           | $480.00           |
| Memorystore (Redis)     | $429.24           |
| Costos Adicionales      | $600.00           |
| **Suma de Costos Anuales** | **$20,321.64**  |
| **Costo Mensual Total Estimado** | **$1,693.47** |


## Control de Cambios

| ID  | Área de Cambio           | Cambio Propuesto                                | Impacto Potencial                              | Decisión Tomada                        |
|-----|--------------------------|-------------------------------------------------|------------------------------------------------|----------------------------------------|
| 001 | Arquitectura             | Implementación de Cloud DNS para gestión de nombres | Mejora la resolución de nombres y el rendimiento | Aprobado, implementar Cloud DNS       |
| 002 | Seguridad                | Añadir reglas adicionales a Cloud Firewall      | Aumenta la protección contra accesos no autorizados | Aprobado, actualizar reglas de Cloud Firewall |
| 003 | Rendimiento y Escalabilidad | Ajuste de parámetros en Cloud Load Balancing   | Optimiza la distribución del tráfico           | Aprobado, ajustar configuración del balanceador de carga |
| 004 | Gestión de Datos         | Cambio de configuración en Redis-MemCache MemoryStore | Mejora el manejo de la caché y rendimiento del sistema | Aprobado, optimizar configuración de Redis |
| 005 | Automatización           | Implementación de Cloud Scheduler para tareas cron | Garantiza la ejecución eficiente de tareas programadas | Aprobado, proceder con la implementación de Cloud Scheduler |
| 006 | Datos Distribuidos       | Implementación de Cloud Spanner para gestionar bases de datos | Ofrece alta disponibilidad y escalabilidad de datos | Aprobado, proceder con la implementación de Cloud Spanner |
| 007 | Almacenamiento de Datos  | Uso de Cloud Storage para almacenamiento escalable | Asegura disponibilidad de datos y recursos multimedia | Aprobado, utilizar Cloud Storage para almacenamiento duradero |
| 008 | Comunicaciones Asíncronas | Integración de Cloud Pub/Sub para manejo de mensajes | Mejora la comunicación entre servicios         | Aprobado, integrar Cloud Pub/Sub en la arquitectura |
| 009 | Monitoreo y Análisis     | Implementación de Cloud Monitoring para seguimiento | Mejora la visibilidad y análisis del rendimiento | Aprobado, establecer Cloud Monitoring para vigilancia continua |
| 010 | Mejora del Rendimiento de CDN | Configuración de Cloud CDN para entrega de contenido | Reduce la latencia y mejora la entrega de contenido | Aprobado, optimizar y configurar Cloud CDN |
