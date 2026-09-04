# Introduction
Para esta tercera fase nos concentramos en identificar los requerimientos de la aplicación y...

# Table of Contents

- [1. Requerimientos funcionales]()
- [2. Escenarios funcionales]()
  - [Caracterización]()
- [3. Escenarios de calidad]()
- [4. Diagrama de clases]()

# Requerimientos funcionales
# Requerimientos Funcionales

## MIEMBROS

### Registro y perfil

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-001 | HU-01 | El sistema debe permitir que un usuario se registre en el Banco de Tiempo. |
| RF-002 | HU-02 | El sistema debe permitir que un usuario verifique su identidad mediante su cuenta institucional de Uniandes. |
| RF-003 | HU-03 | El sistema debe permitir que un usuario cree, complete y actualice su perfil, incluyendo información sobre sus habilidades e intereses. |
| RF-004 | HU-04 | El sistema debe permitir que un usuario cambie su estado de actividad para controlar si aparece o no disponible ante otros usuarios. |

### Manejo de servicios ofrecidos

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-005 | HU-05 | El sistema debe permitir que un usuario añada servicios al catálogo de servicios ofrecidos en su perfil. |
| RF-006 | HU-06 | El sistema debe permitir que un usuario asocie una o más categorías de servicio permitidas a cada servicio que ofrece. |
| RF-007 | HU-07 | El sistema debe permitir que un usuario añada imágenes y una descripción detallada a las publicaciones de los servicios que ofrece. |
| RF-008 | HU-08 | El sistema debe permitir que un usuario elimine servicios del catálogo de servicios de su perfil. |
| RF-009 | HU-09 | El sistema debe permitir que un usuario oculte temporalmente un servicio de su catálogo y pueda volver a habilitarlo posteriormente. |

### Publicación de Peticiones de Ayuda

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-010 | HU-10 | El sistema debe permitir que un usuario publique una petición de ayuda indicando el servicio que necesita. |
| RF-011 | HU-11 | El sistema debe permitir asociar una o más categorías de servicio permitidas a una petición de ayuda. |
| RF-012 | HU-12 | El sistema debe permitir que un usuario busque miembros que ofrezcan los servicios que necesita y les envíe solicitudes de ayuda. |

### Búsqueda y consulta

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-013 | HU-13 | El sistema debe permitir buscar usuarios mediante palabras clave asociadas a los servicios que ofrecen. |
| RF-014 | HU-14 | El sistema debe permitir buscar usuarios por nombre para consultar su perfil y establecer contacto con ellos. |
| RF-015 | HU-15 | El sistema debe permitir filtrar las peticiones de ayuda publicadas en el feed mediante palabras clave. |

### Comunicación y coordinación

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-016 | HU-16 | El sistema debe permitir que un usuario responda a una petición de ayuda publicada por otro usuario. |
| RF-017 | HU-17 | El sistema debe permitir que un usuario acepte una solicitud directa de prestación de servicio recibida. |
| RF-018 | HU-18 | El sistema debe proporcionar un medio de comunicación entre miembros dentro de la aplicación para coordinar intercambios. |
| RF-019 | HU-19 | El sistema debe permitir que los usuarios involucrados en un intercambio acuerden y registren la fecha de prestación del servicio y la cantidad de horas correspondiente. |
| RF-020 | HU-20 | El sistema debe expirar automáticamente una solicitud de ayuda que no haya sido aceptada dentro de un plazo de 3 días. |
| RF-021 | HU-21 | El sistema debe permitir que las partes involucradas cancelen de común acuerdo un servicio previamente aceptado antes de su prestación. |

### Transacciones e intercambio de horas

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-022 | HU-22 | El sistema debe permitir que un usuario utilice las horas o créditos disponibles en su saldo para recibir servicios. |
| RF-023 | HU-23 | El sistema debe permitir que las partes involucradas confirmen que un servicio acordado fue efectivamente prestado. |
| RF-024 | HU-24 | El sistema debe transferir las horas previamente acordadas desde la cuenta del receptor del servicio hacia la cuenta del prestador una vez confirmada la prestación del servicio. |
| RF-025 | HU-25 | El sistema debe generar los datos de la transacción a partir de la información previamente registrada en el acuerdo de servicio. |
| RF-026 | HU-26 | El sistema debe permitir que un usuario transfiera voluntariamente horas o créditos a otro miembro en forma de donación. |

### Actividades grupales

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-027 | HU-27 | El sistema debe permitir crear acuerdos de servicio que involucren una relación de uno a muchos o de muchos a uno. |
| RF-028 | HU-28 | El sistema debe permitir asignar créditos a miembros por actividades realizadas en beneficio de la comunidad, incluso cuando no exista un receptor individual del servicio. |
| RF-029 | HU-29 | El sistema debe permitir que los usuarios participen en eventos y actividades grupales utilizando créditos de tiempo cuando corresponda. |

### Saldo e historial

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-030 | HU-30 | El sistema debe permitir que cada usuario consulte su saldo actual de horas o créditos. |
| RF-031 | HU-31 | El sistema debe permitir que cada usuario consulte su historial de movimientos, incluyendo los servicios prestados, recibidos, créditos obtenidos y transferencias realizadas. |

### Notificaciones

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-032 | HU-32 | El sistema debe permitir que un usuario configure notificaciones relacionadas con peticiones de ayuda que coincidan con sus habilidades o servicios ofrecidos. |
| RF-033 | HU-33 | El sistema debe notificar a un usuario cuando reciba una solicitud directa de ayuda de otro miembro. |
| RF-034 | HU-34 | El sistema debe notificar al autor de una petición de ayuda cuando otro usuario manifieste su intención de prestarle el servicio solicitado. |
| RF-035 | HU-35 | El sistema debe notificar al solicitante cuando otro usuario acepte una solicitud directa de ayuda. |
| RF-036 | HU-36 | El sistema debe notificar al usuario cuando una solicitud de ayuda realizada por él expire. |

### Comunidad y grupos

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-037 | HU-37 | El sistema debe permitir que un usuario bloquee o reporte a otro miembro por comportamiento inapropiado y debe remitir el caso para revisión administrativa. |

### Posts

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-038 | HU-38 | El sistema debe permitir crear publicaciones conjuntas asociadas a dos o más usuarios que hayan participado en una actividad compartida. |
| RF-039 | HU-39 | El sistema debe permitir que, dentro de una publicación conjunta, un usuario otorgue un reconocimiento a otro participante de la publicación. |
| RF-040 | HU-40 | El sistema debe permitir que los usuarios den "like" a las publicaciones de otros miembros. |
| RF-041 | HU-41 | El sistema debe mostrar la cantidad de "likes" recibidos por una publicación. |

### Sobre Miembros Jurídicos

Actualmente no se han definido historias de usuario asociadas a esta categoría.

---

## MODERADORES

### Contenido y moderación

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-042 | HU-42 | El sistema debe permitir que un administrador consulte el contenido publicado por los miembros de la comunidad. |
| RF-043 | HU-43 | El sistema debe permitir que un administrador modifique o elimine contenido publicado cuando sea necesario, incluyendo contenido considerado inapropiado. |

### Intercambios, horas y créditos

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-044 | HU-44 | El sistema debe permitir que un administrador consulte y gestione incidencias relacionadas con intercambios entre miembros. |

### Supervisión y safeguarding

| ID | HU asociada | Requerimiento funcional |
|---|---:|---|
| RF-045 | HU-45 | El sistema debe permitir que un administrador consulte los saldos de horas o créditos de los miembros del Banco de Tiempo. |
| RF-046 | HU-46 | El sistema debe permitir que un administrador establezca y gestione un canal de comunicación con las partes involucradas en un caso reportado. |

# Escenarios funcionales

# Escenarios de calidad

# Diagrama de clases


