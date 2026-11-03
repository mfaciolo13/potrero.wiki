# Planning Sprint 1

**Fecha de la planning:** 02/11/2026
**Sprint:** 03/11 al 16/11 (2 semanas)
**Foco:** dejar la base técnica y de diseño lista y cubrir el flujo de usuarios y equipos.

En esta planning se cargó el backlog pensando en tres sprints, con el foco puesto en el Sprint 1.

Se parte de los acuerdos de la [retro del Sprint 0](Retro-Sprint-0), entre ellos la guía de estilo del frontend.

## Capacidad

| Persona | Capacidad | Rol en el sprint |
|---|---|---|
| Mayco | Alta | Base técnica, design system, modelo de datos y autenticación |
| Amiel | 20 % | Investigación, documentación y la historia de políticas |

Amiel se reincorpora de a poco y llega a ritmo normal entre el final de este sprint y el comienzo del siguiente. Detalle en [Capacidad del equipo](Capacidad-del-equipo).

## Backlog del sprint

La historia HU-04 (#39) agrupa la base técnica y de equipo, con 5 puntos. Sus tareas suman 10,5 puntos aparte, por lo que no se cuenta en el total.

### Base técnica (Mayco)

| Issue | Tarea | Puntos |
|---|---|---|
| #82 | Crear el design system y el tema propio de la app | 2 |
| #83 | Diseñar el modelo de datos completo | 2 |
| #84 | Validar el token de Supabase en la API y asociar usuario con rol | 2 |
| #85 | Definir los roles del sistema y cómo se asigna el de admin | 1 |
| #86 | Configurar CORS en la API | 0,5 |
| #87 | Configurar EAS y el build de desarrollo para Android | 1 |
| #88 | Crear los buckets de almacenamiento y sus permisos | 1 |
| #89 | Redactar las políticas de uso y de privacidad | 1 |
| #90 | Sumar a Amiel al repositorio y a los servicios (hecho) | 0,5 |

### Amiel

| Issue | Tarea | Puntos |
|---|---|---|
| #91 | Alinear el README y las épicas con el informe | 0,5 |
| #94 | Investigar el servicio de verificación de identidad con DNI y selfie | 1 |
| #40 | RF-02 Aceptar las políticas de uso | 1 |

### Historias de usuario

| Issue | Historia | Puntos | Responsable |
|---|---|---|---|
| #4 | RF-01 Iniciar sesión con mail o Google | 5 | Mayco |
| #41 | RF-03 Verificar la identidad con DNI y selfie | 5 | Sin asignar |
| #42 | RF-04 Declarar la región | 1 | Sin asignar |
| #43 | RF-05 Elegir el rol de jugador u organizador | 1 | Sin asignar |
| #44 | RF-06 Consultar torneos, tablas, fixture, perfiles y reviews sin cuenta | 3 | Sin asignar |
| #48 | RF-10 Crear un equipo | 2 | Sin asignar |
| #49 | RF-11 Postularse a un equipo | 2 | Sin asignar |
| #50 | RF-12 Aceptar o rechazar postulaciones | 2 | Sin asignar |
| #52 | RF-14 Inscribir el equipo a un torneo de su región | 3 | Sin asignar |
| #53 | RF-15 Crear un torneo con reglas, cuota, multa y costo de arbitraje | 3 | Sin asignar |
| #79 | RF-41 Cerrar sesión | 1 | Sin asignar |
| #80 | RF-42 Editar el perfil | 2 | Sin asignar |

## Totales

| Responsable | Puntos |
|---|---|
| Mayco | 16 |
| Amiel | 2,5 |
| Sin asignar | 25 |
| **Total del sprint** | **43,5** |

## Riesgos y puntos abiertos

- **Reparto pendiente.** Hay 25 puntos de historias sin responsable. Si todos quedaran en Mayco, su carga subiría a 41 puntos, que supera lo razonable para dos semanas. Hay que decidir qué historias entran de verdad en el sprint.
- **Capacidad de Amiel.** Con 20 % cubre los 2,5 puntos asignados, y no mucho más.
- **Dependencia de diseño.** El design system (#82) y el Figma son requisito previo de las pantallas de las historias.
- **Verificación de identidad.** RF-03 depende de la investigación #94 para elegir el servicio.

## Objetivo propuesto

Que un usuario pueda registrarse, aceptar las políticas, elegir su región y su rol, y que un capitán pueda crear un equipo y recibir postulaciones, sobre una base técnica con autenticación y diseño listos.
