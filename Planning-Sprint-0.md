# Planning Sprint 0

**Fecha de la planning:** 31/10/2026
**Sprint:** 30/10 al 02/11 (4 días)
**Estado:** completo

## Contexto

Fue la primera planning del equipo y obligó a repensar el trabajo desde cero. A partir de ahí se definieron las tareas iniciales, orientadas sobre todo a dejar las bases técnicas del proyecto.

## Alcance acordado

- Aplicación web y mobile, manteniendo React Native con Expo.
- Los torneos se crean por región. Los organizadores crean sus torneos dentro de su región, con sus reglas.
- Estructura de la app: inicio (información de torneos y novedades), torneos, equipos y perfil de jugador.
- Como dueños de la app, el equipo define las políticas y reglas que deben cumplir organizadores y jugadores.

### Torneos
- Solo equipos verificados pueden postularse.
- La categoría es libre al inicio. A futuro se podría plantear -30 y +30.
- La inscripción del equipo es gratis y se cobra por fecha.
- Si un equipo no paga una fecha queda en deuda y debe saldarla para jugar la siguiente. Con una cuota vencida todavía puede jugar una fecha.
- 16 equipos. El organizador decide la configuración: liga, 2 zonas de 8 o 4 zonas de 4.
- El organizador estipula el costo de arbitraje. No puede haber un partido sin árbitro.

### Equipos
- Solo jugadores verificados pueden postularse.
- Cada equipo tiene una región y solo puede anotarse en torneos de esa región.

### Roles
- **Usuario base:** puede entrar como invitado a ver torneos, equipos y noticias. Para verificarse debe cumplir las políticas y elegir si es jugador u organizador.
  - **Jugador:** se verifica la zona con foto del DNI. Si no coincide el domicilio se pide prueba de dirección. La geolocalización queda como apoyo si hace falta.
  - **Organizador:** demuestra que puede organizar, mostrando las instalaciones propias o dónde hostea. Una vez verificado puede crear torneos.
- **Organizador:** no puede participar de su torneo ni de otros. Carga los resultados de cada fecha a partir de los datos del árbitro y envía el link de invitación al árbitro. Un perfil de jugador para organizadores queda fuera del MVP.
- **Árbitro:** entra por invitación del organizador, por lo que la verificación queda por definir. Carga los resultados de los partidos que arbitra.
- **Jugador:** una vez verificado puede postularse a un equipo.
- **Capitán:** jugador que crea su equipo. Acepta o rechaza postulaciones, puede postularse a otros equipos y no puede jugar con dos equipos en el mismo torneo.

## Resultado

Sprint cerrado con todas las tareas hechas por Mayco, ya que Amiel estaba de vacaciones.

- Monorepo, CI en cada pull request, protección de `main` y templates.
- App React Native con Expo y API Node con TypeScript, Express y Zod.
- Prisma con migración inicial aplicada en Supabase y API desplegada en Railway.
- Renombre del proyecto a Potrero y carga del product backlog en el tablero.

**Puntos completados:** 13 en tareas, más 7 en las historias HU-01, HU-02 y HU-03. Ver nota sobre el conteo en [Planning Sprint 1](Planning-Sprint-1).
