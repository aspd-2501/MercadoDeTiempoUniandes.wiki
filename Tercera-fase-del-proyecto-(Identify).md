# Introduction
Para esta tercera fase nos concentramos en identificar los requerimientos de la aplicación y...

# Table of Contents

- [1. Requerimientos funcionales]()
- [2. Escenarios de calidad]()
- [3. Diagrama de clases]()

# Requerimientos funcionales

| ID | Historia de origen | Categoría | Actor | Requerimiento funcional |
| --- | --- | --- | --- | --- |
| RF-001 | HU-01 | Registro y perfil | Miembro | El sistema debe permitir el registro de nuevos miembros en el Banco de Tiempo. |
| RF-002 | HU-02 | Registro y perfil | Miembro | El sistema debe permitir la identificación verificable de los miembros mediante su cuenta Uniandes. |
| RF-003 | HU-03 | Registro y perfil | Miembro | El sistema debe permitir a los miembros crear y completar su perfil con sus habilidades e intereses. |
| RF-004 | HU-04 | Registro y perfil | Miembro | El sistema debe permitir a los miembros cambiar su estado de actividad para aparecer o dejar de aparecer ante otros miembros. |
| RF-005 | HU-05 | Manejo de servicios ofrecidos | Miembro | El sistema debe permitir a los miembros añadir servicios al catálogo de su perfil para que puedan ser encontrados por personas que necesitan esos servicios. |
| RF-006 | HU-06 | Manejo de servicios ofrecidos | Miembro | El sistema debe permitir asociar a los servicios ofrecidos las categorías de servicio permitidas en el Banco de Tiempo. |
| RF-007 | HU-07 | Manejo de servicios ofrecidos | Miembro | El sistema debe permitir añadir imágenes y una descripción detallada a las publicaciones de servicios ofrecidos. |
| RF-008 | HU-08 | Manejo de servicios ofrecidos | Miembro | El sistema debe permitir remover servicios del catálogo del perfil para que dejen de estar disponibles en las búsquedas. |
| RF-009 | HU-09 | Manejo de servicios ofrecidos | Miembro | El sistema debe permitir ocultar servicios del catálogo para que no sean visibles a otros miembros y puedan volver a ofrecerse posteriormente. |
| RF-010 | HU-10 | Publicación de Peticiones de Ayuda | Miembro | El sistema debe permitir publicar posts de ayuda que indiquen el servicio requerido y sean visibles para otros miembros. |
| RF-011 | HU-11 | Publicación de Peticiones de Ayuda | Miembro | El sistema debe permitir asociar las categorías de servicio permitidas a un post de ayuda para facilitar su aparición ante miembros que ofrecen esos tipos de servicios. |
| RF-012 | HU-12 | Publicación de Peticiones de Ayuda | Miembro | El sistema debe permitir buscar miembros que ofrecen las ayudas o servicios requeridos y enviarles solicitudes de ayuda. |
| RF-013 | HU-13 | Búsqueda y consulta | Miembro | El sistema debe permitir buscar miembros mediante palabras clave de los servicios que ofrecen para facilitar el envío de solicitudes de ayuda directas. |
| RF-014 | HU-14 | Búsqueda y consulta | Miembro | El sistema debe permitir buscar miembros por su nombre para contactarlos directamente y acordar la prestación de un servicio. |
| RF-015 | HU-15 | Búsqueda y consulta | Miembro | El sistema debe permitir filtrar por palabras clave los posts de ayuda que aparecen en el feed. |
| RF-016 | HU-16 | Comunicación y coordinación | Miembro | El sistema debe permitir responder a un post de ayuda para coordinar la prestación del servicio con quien solicitó la ayuda. |
| RF-017 | HU-17 | Comunicación y coordinación | Miembro | El sistema debe permitir aceptar una solicitud de ayuda recibida para establecer contacto con la persona que la realizó. |
| RF-018 | HU-18 | Comunicación y coordinación | Miembro | El sistema debe proporcionar un medio de comunicación dentro de la aplicación para que los miembros coordinen los detalles de sus intercambios. |
| RF-019 | HU-19 | Comunicación y coordinación | Miembro | El sistema debe permitir acordar entre miembros la fecha de prestación de un servicio y la cantidad de horas que valdrá, y utilizar lo acordado para facilitar el intercambio automático de horas una vez prestado el servicio. |
| RF-020 | HU-20 | Comunicación y coordinación | Miembro | El sistema debe expirar las solicitudes de ayuda que no hayan sido aceptadas en un plazo de 3 días. |
| RF-021 | HU-21 | Comunicación y coordinación | Miembro | El sistema debe permitir que los miembros acuerden el retiro de un acuerdo de servicio cuando quien aceptó prestarlo ya no pueda hacerlo. |
| RF-022 | HU-22 | Transacciones e intercambio de horas | Miembro | El sistema debe permitir utilizar las horas o créditos acumulados para recibir un servicio. |
| RF-023 | HU-23 | Transacciones e intercambio de horas | Miembro | El sistema debe permitir que tanto quien ofrece como quien pide ayuda confirme que el servicio acordado fue prestado. |
| RF-024 | HU-24 | Transacciones e intercambio de horas | Miembro | El sistema debe transferir de la cuenta de quien recibe el servicio a la del prestador las horas previamente acordadas, al confirmarse la debida prestación del servicio. |
| RF-025 | HU-25 | Transacciones e intercambio de horas | Miembro | El sistema debe extraer los datos de una transacción directamente del acuerdo de servicio para evitar su introducción nuevamente. |
| RF-026 | HU-26 | Transacciones e intercambio de horas | Miembro | El sistema debe permitir donar horas o créditos a otro miembro elegido por quien realiza la donación. |
| RF-027 | HU-27 | Actividades grupales | Miembro | El sistema debe permitir crear acuerdos de servicio de uno a muchos o de muchos a uno para realizar intercambios que involucren a varias personas. |
| RF-028 | HU-28 | Actividades grupales | Miembro | El sistema debe permitir recibir créditos por actividades realizadas para la comunidad, incluso cuando no exista un receptor individual. |
| RF-029 | HU-29 | Actividades grupales | Miembro | El sistema debe permitir participar en eventos y actividades grupales utilizando créditos de tiempo. |
| RF-030 | HU-30 | Saldo e historial | Miembro | El sistema debe permitir consultar el saldo de horas disponibles. |
| RF-031 | HU-31 | Saldo e historial | Miembro | El sistema debe permitir consultar el historial de movimientos e intercambios, incluyendo las ayudas prestadas y recibidas. |
| RF-032 | HU-32 | Saldo e historial | Miembro | El sistema debe permitir consultar los acuerdos de servicio pendientes. |
| RF-033 | HU-33 | Notificaciones | Miembro | El sistema debe permitir configurar notificaciones sobre la aparición de posts de ayuda que se ajusten a las habilidades del miembro. |
| RF-034 | HU-34 | Notificaciones | Miembro | El sistema debe notificar al miembro cuando otro miembro le envíe una solicitud de ayuda. |
| RF-035 | HU-35 | Notificaciones | Miembro | El sistema debe notificar a quien publicó un post de ayuda cuando otra persona acceda a ayudarle por medio de dicho post. |
| RF-036 | HU-36 | Notificaciones | Miembro | El sistema debe notificar al miembro cuando otra persona acepte una solicitud de ayuda que haya realizado. |
| RF-037 | HU-37 | Notificaciones | Miembro | El sistema debe notificar al miembro cuando expire una solicitud de ayuda que haya realizado. |
| RF-038 | HU-38 | Comunidad y grupos | Miembro | El sistema debe permitir bloquear o reportar a otro miembro por comportamiento inapropiado, de manera que los casos reportados puedan ser gestionados por un moderador. |
| RF-039 | HU-39 | Posts | Miembro | El sistema debe permitir crear posts conjuntos sobre actividades realizadas con otros miembros para compartir públicamente experiencias positivas. |
| RF-040 | HU-40 | Posts | Miembro | El sistema debe permitir asignar un reconocimiento a otro miembro participante al crear un post conjunto. |
| RF-041 | HU-41 | Posts | Miembro | El sistema debe permitir dar like a los posts de otros miembros. |
| RF-042 | HU-42 | Posts | Miembro | El sistema debe permitir consultar la cantidad de likes recibidos por un post en el que participa el miembro. |
| RF-043 | HU-43 | Contenido y moderación | Moderador | El sistema debe permitir consultar el contenido publicado para supervisar el buen funcionamiento de la comunidad. |
| RF-044 | HU-44 | Contenido y moderación | Moderador | El sistema debe permitir modificar o eliminar contenido publicado, incluyendo publicaciones inapropiadas, cuando sea necesario. |
| RF-045 | HU-45 | Intercambios, horas y créditos | Moderador | El sistema debe permitir gestionar incidencias relacionadas con los intercambios para facilitar su resolución. |
| RF-046 | HU-46 | Supervisión y safeguarding | Moderador | El sistema debe permitir consultar los balances de los miembros para supervisar el funcionamiento del Banco de Tiempo. |
| RF-047 | HU-47 | Supervisión y safeguarding | Moderador | El sistema debe permitir establecer un canal de comunicación con las partes involucradas en un caso reportado para gestionarlo mediante el diálogo. |

# Escenarios de calidad

1.  
| Nombre | Carga rápida del feed bajo mucha actividad|  
|---------------|---------------------------------|  
| Atributos de Calidad |Rendimiento, escalabilidad, responsiveness |  
| Estado de la app y Contexto | Un miembro entra a su feed para explorar los posts de ayuda actuales mientras otros cientos de usuarios están también activos. |  
| Cambios en Contexto | El backend llega a un pico de actividad de 1000+ usuarios concurrentes. |  
| Reacción del sistema |  |   

2.  
| Nombre | Respuesta a post de ayuda con conexión inconsistente |  
|---------------|---------------------------------|  
| Atributos de Calidad | Fiabilidad |  
| Estado de la app y Contexto | Un miembro ve un post de ayuda en su feed y lo responde para tomar uno de sus cupos (sea de petición o de servicio) mientras la app funciona con normalidad. |  
| Cambios en Contexto | Poco antes de poder responder al post, la conexión a internet del usuario se pierde. |  
| Reacción del sistema |  |     

3.
| Nombre | Adaptación de UI a tamaño de pantalla |  
|---------------|---------------------------------|  
| Atributos de Calidad | Usabilidad, portabilidad |  
| Estado de la app y Contexto | Un miembro ingresa a la app desde el navegador de su computador |  
| Cambios en Contexto | El usuario cambia el tamaño de la pestaña en la que tiene abierta la aplicación, reduciendo su tamaño a la mitad.  |  
| Reacción del sistema |  |    

4.  
| Nombre | |  
|---------------|---------------------------------|  
| Atributos de Calidad | |  
| Estado de la app y Contexto |  |  
| Cambios en Contexto |  |  
| Reacción del sistema |  |     

5.  
| Nombre | |  
|---------------|---------------------------------|  
| Atributos de Calidad | |  
| Estado de la app y Contexto |  |  
| Cambios en Contexto |  |  
| Reacción del sistema |  |     

6.  
| Nombre | |  
|---------------|---------------------------------|  
| Atributos de Calidad | |  
| Estado de la app y Contexto |  |  
| Cambios en Contexto |  |  
| Reacción del sistema |  |   


# Diagrama de clases


