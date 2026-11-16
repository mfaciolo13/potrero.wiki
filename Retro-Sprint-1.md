# Retrospectiva Sprint 1

**Fecha:** 16/11/2026
**Sprint evaluado:** 03/11 al 16/11
**Participantes:** Mayco y Amiel

Terminamos la base para que alguien pueda entrar a la app y aceptar las políticas, y dejamos armada la infraestructura para publicar (TestFlight, OTA, web). No llegamos a los requerimientos de equipos, torneos y árbitros que el sprint tenía en el tablero.

## Qué salió bien

- Estamos contentos con los progresos del sprint.
- El flujo de acceso quedó completo: login con mail o Google, aceptación de políticas, cierre de sesión y un error con reintento cuando falla la carga del perfil.
- La app ya está en TestFlight y las actualizaciones por OTA funcionan con un canal por perfil.

## Qué mejorar

- Subestimamos la capacidad que teníamos este sprint.
- A completar con el resto de lo que salió de la retro.

## Acciones para el Sprint 2

- Planificar el Sprint 2 con la velocity real de este sprint y la capacidad de los dos, que ahora trabajan en paralelo (ver [Capacidad del equipo](Capacidad-del-equipo)).
- Tener el link del frame de Figma en el ticket antes de empezar una pantalla.
- Antes de mandar una OTA que agrega un módulo nativo, subir la versión de la app y hacer un build nuevo.

## Qué se entregó

**Acceso a la app (RF-01, RF-02, RF-41).** Se puede entrar con mail y contraseña o con Google, aceptar la versión vigente de las políticas y cerrar sesión. La navegación decide a dónde mandar a cada persona según una etapa: sin sesión va al login, sin políticas aceptadas va a "Antes de empezar", y si todo está en orden entra a Inicio. Si falla la carga del perfil, la app muestra un error con reintento en lugar de dejar pasar (#116). En la API, las escrituras de quien no aceptó las políticas se rechazan con 403 (#115).

**API.** Validación del token de Supabase y asociación con el usuario y su rol (#84), roles del sistema y cómo se asigna el de admin (#85), modelo de datos completo (#83), CORS configurable por variable de entorno (#86) y buckets de almacenamiento con sus permisos (#88).

**App móvil.** Design system y tema propio (#82), con la pantalla de login rehecha a partir del Figma. Build de desarrollo y perfiles de EAS (#87), OTA con un canal por perfil, la web publicada en EAS Hosting y el primer build en TestFlight con el bundle id definitivo `com.potrero.mobile`.

**Documentación.** Políticas de uso y de privacidad redactadas (#89), investigación sobre verificación de identidad con DNI y selfie (#94), README y épicas alineados con el informe (#91) y la lógica de fixture, tabla y reglas de pago migrada a `packages/domain` (#92).

Se cerraron 17 tareas del sprint en el tablero y 68 commits entraron a `main` en estas dos semanas. Además de lo del sprint, se cerraron cosas que el tablero tenía en otros sprints (ver más abajo).

## Qué no se hizo

Quedaron sin empezar los diez requerimientos que el sprint traía de equipos y torneos, más identidad y región:

| Ticket | Requerimiento |
| --- | --- |
| #41 | RF-03 Verificar la identidad con DNI y selfie |
| #42 | RF-04 Declarar la región |
| #43 | RF-05 Elegir el rol de jugador u organizador |
| #44 | RF-06 Consultar torneos, tablas y fixture sin cuenta |
| #48 | RF-10 Crear un equipo |
| #49 | RF-11 Postularse a un equipo |
| #50 | RF-12 Aceptar o rechazar postulaciones |
| #52 | RF-14 Inscribir el equipo a un torneo de su región |
| #53 | RF-15 Crear un torneo con reglas, cuota y multa |
| #80 | RF-42 Editar el perfil |

En la retro vimos que subestimamos la capacidad que teníamos: se hizo bastante más de lo que el tablero mostraba. Además de las tareas del sprint, se resolvió trabajo que no estaba planificado: cambiar el bundle id y crear la app de nuevo en App Store Connect, resolver bugs de navegación que solo se veían en el iPhone y rehacer el login cuando vimos que no respetaba el Figma. Los requerimientos de arriba quedaron para el Sprint 2.

## Qué pasa al Sprint 2

Los diez tickets de arriba pasan al Sprint 2 sin cambios. El orden que proponemos:

1. **#43 RF-05, elegir el rol.** Es la siguiente etapa del flujo de acceso, después de las políticas, y destraba lo que depende del rol.
2. **#42 RF-04, región.** Se pide justo después del rol y el resto de los flujos filtra por región.
3. **#80 RF-42, editar el perfil**, que reutiliza los campos de los dos anteriores.
4. **#48, #49 y #50**, el circuito de equipos, en ese orden.
5. **#53 y #52**, crear torneos e inscribir equipos.
6. **#44, consulta sin cuenta.** Tiene que convivir con el flujo de acceso: la navegación pública no puede quedar detrás del login.
7. **#41 RF-03, verificación de identidad**, al final: depende de elegir el servicio a partir de la investigación de #94 y es el que más puede moverse.

Fuera de sprint:

- **#117, revisión legal de las políticas.** Queda en el backlog sin sprint porque depende de que un abogado las revise y no tenemos fecha. Mientras tanto la app muestra los borradores con los datos entre corchetes. Cuando se cierre hay que subir `CURRENT_POLICIES_VERSION` para que todos vuelvan a aceptar.
- **#126, deuda técnica.** Pasar las etapas de acceso a una constante compartida en lugar de comparar contra strings sueltos. Salió de una observación en la revisión del PR #125.

## Cosas que quedaron colgadas

Pendientes que no son tickets del tablero y conviene no perder:

- **Migración de storage sin aplicar.** La migración `20261107120000_storage_buckets` existe pero no se corrió en la base (`npm run db:deploy` desde `apps/api`). Hasta entonces los buckets de #88 no existen en el entorno.
- **Sign in with Apple.** Apple lo exige si la app ofrece login con Google. Hace falta antes de publicar en el App Store y todavía no tiene issue.
- **Google OAuth en modo de prueba.** La pantalla de consentimiento está en testing, así que solo pueden entrar los usuarios de prueba cargados.
- **Mails de confirmación.** Supabase exige confirmar el mail y usa el SMTP por defecto, que tiene un límite bajo de envíos. Hay que revisar que el Site URL sea `https://potrero.expo.app` y, cuando haya más usuarios, configurar un SMTP propio.
- **URLs de las páginas legales.** Ahora son `/privacy` y `/delete-account`. Si ya se cargaron en App Store Connect o en Google Play con las rutas viejas, hay que actualizarlas. La web necesita un nuevo deploy con `eas deploy` para que existan.
- **Play Console.** La app de Android todavía no se creó.
- **TestFlight.** Hay que sumarse como tester interno y confirmar que el build 0.1.0 llega bien. Si el envío falla con `EAS_ASC_REQUIRED_AGREEMENTS_MISSING_OR_EXPIRED`, falta aceptar los acuerdos de Apple en App Store Connect.

## Decisiones y aprendizajes del sprint

- **Runtime en 0.1.0.** Sumar `react-native-svg` agregó código nativo. Con la política `appVersion`, una OTA con ese cambio habría roto los builds viejos de TestFlight, así que subimos la versión. Regla para adelante: cada módulo nativo nuevo requiere un build nuevo y subir la versión antes de mandar OTA.
- **Bundle id.** Apple reserva el identificador de una app eliminada de App Store Connect, entonces no se pudo reutilizar `com.mfaciolo.potrero`. Quedó `com.potrero.mobile` en iOS y Android.
- **Navegación.** Cuando la pantalla de destino estaba protegida, Expo Router caía en una pantalla impredecible (en nuestro caso, la de privacidad). La solución fue una ruta de entrada siempre disponible, `index`, que redirige según la etapa.
- **Todo en inglés.** Los identificadores, y también los nombres de las rutas y archivos de `app/`, van en inglés; los textos visibles y los comentarios en español. Está en `docs/guia-estilo-frontend.md`.
- **Mirar el Figma antes de armar una pantalla.** El primer login se construyó sin abrir el diseño y hubo que rehacerlo. Para las pantallas que siguen, el link del frame de Figma tiene que estar en el ticket antes de empezar.

## Orden del tablero

El tablero tiene algunas tareas fuera de su sprint real. #102, #103, #105 y #112 se terminaron en este sprint pero figuran como Sprint 0, y #92 y #93 figuran como Sprint 2 aunque ya están cerradas. No cambia el avance, pero conviene corregirlo si se va a medir la velocidad por sprint.
