<div class="portada">

# Informe de pruebas

**Gestal / UniService**

Sistema Web para la Gestión Integral de Servicios Universitarios

Fase IV · Entrega final (`v1.0.0`) · 02/12/2026

Grupo 3 · Taller de construcción de software web · UNMSM, FISI, 2026-II

Responsable: Persona 5 (QA Lead)

</div>

## 1. Alcance y objetivos

Este informe consolida la estrategia, ejecución y resultados de las pruebas realizadas para el cierre de la Fase IV de Gestal / UniService. Abarca pruebas unitarias, de integración, funcionales y de regresión, seguridad de caja negra, análisis estático y dinámico (SAST/DAST), accesibilidad, compatibilidad cross-browser y responsive, rendimiento, respaldo/restauración, así como los instrumentos de aceptación (UAT) y usabilidad.

Se complementa con `06-Evidencias/EVIDENCIAS-TECNICAS.pdf` (P2), `02-Documentacion/ANEXO-MEJORAS-UI-UX.pdf` (P3) y `06-Evidencias/INDICE-DE-EVIDENCIAS.pdf` (P5).

## 2. Entornos y versiones evaluadas

| Entorno | Componente | Revisión / Dirección | Uso en QA |
| --- | --- | --- | --- |
| Staging | Frontend (Vercel) | `frontend-uni@0d950e3` · <https://frontend-uni-tdk7.vercel.app> | Pruebas funcionales, cabeceras, CSP, demo |
| Staging | Backend (Render) | `backend-uni@6e34209` · <https://uniservice-backend-staging.onrender.com> | Pruebas funcionales, seguridad caja negra, DAST, smoke k6 |
| Producción | Frontend y Backend | `v1.0.0` · <https://frontend-uni-wx9m.vercel.app> / <https://uniservice-backend-prod.onrender.com> | Smoke de producción |
| CI (GitHub Actions) | Backend, Frontend e Infra | `backend-uni@6e34209`, `frontend-uni@0d950e3`, `infra-uni@v1.0.0` | Unitarias, integración, E2E cross-browser, axe, CodeQL |
| Local (Windows 11 / Docker) | Frontend y pila de observabilidad | `frontend-uni@0d950e3`, Docker Compose + MySQL 8.4.13 | Lint, Vitest, build, k6 carga/estrés, Grafana/Tempo |

La batería funcional de caja negra se ejecutó el 27/11/2026 sobre `8136b68`. El defecto `DEF-01` se corrigió y se revalidó el 02/12/2026 sobre `6e34209`.

## 3. Resumen ejecutivo de pruebas automatizadas

| Suite / Herramienta | Repositorio / Entorno | Ejecutadas | Aprobadas | Omitidas | Fallidas | Evidencia |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| JUnit 5 (unitarias) | `backend-uni` CI (`6e34209`) | 13 | 13 | 0 | 0 | Run `46925358947` |
| Failsafe + Testcontainers MySQL 8.4 (integración) | `backend-uni` CI (`6e34209`) | 95 | 95 | 0 | 0 | Run `46925358947` |
| `staging-smoke` (API en vivo) | `backend-uni` CI (`6e34209`) | 1 flujo | 1 | 0 | 0 | Run `46927161131` |
| ESLint + compilación Vite | `frontend-uni` local y CI (`0d950e3`) | 2 checks | 2 | 0 | 0 | Verificado local y run `46083003177` |
| Vitest + Testing Library (unitarias/componentes) | `frontend-uni` local y CI (`0d950e3`) | 289 (46 archivos) | 289 | 0 | 0 | Verificado local (17,60 s) y run `46083003177` |
| Playwright E2E + axe-core (4 proyectos) | `frontend-uni` CI (`0d950e3`) | 112 | 108 | 4 | 0 | Run `46083003177` (3,1 min) |
| CodeQL SAST (Java y JS/TS) | `backend-uni` y `frontend-uni` CI | 2 análisis | 2 | 0 | 0 | Runs `46075021436` y `46083003163` |
| Infra CI (Compose, variables, scripts, secretos) | `infra-uni` CI (`942adc6`) | 2 jobs | 2 | 0 | 0 | Run `46084152235` |

> Nota sobre las 4 pruebas omitidas en Playwright: corresponden al mismo caso de revocación de sesión única (1 por cada proyecto de la matriz), que requiere API real y no MSW. Ese comportamiento se verificó directamente contra el backend real en `AuthIT` y en el caso `QA-07` sobre staging.

## 4. Pruebas funcionales y de seguridad de caja negra en staging (P5)

El 27/11/2026 se ejecutó una batería directa de 19 casos de prueba de caja negra contra staging (`backend-uni@8136b68` y `frontend-uni@0d950e3`), cubriendo salud, cabeceras, los 7 roles demo, sesión única, datos de Fase IV (`LAB-10` y `CANCHA-01`), ciclo completo de solicitudes (`SOL-2026-000019`), autorización por rol y área, IDOR, carga de archivos maliciosos, administración, indicadores y límite de intentos de login.

| ID | Categoría | Caso de prueba | Resultado | Evidencia observada |
| --- | --- | --- | --- | --- |
| QA-01 | Salud | `GET /actuator/health` público sin detalles internos | Aprobado | HTTP 200; JSON contiene únicamente `status: UP` y `groups`. |
| QA-02 | Salud | `GET /api/v1/status` público operativo | Aprobado | HTTP 200; `{"service":"backend","status":"UP"}`. |
| QA-03 | Seguridad | `GET /actuator/prometheus` anónimo rechazado | Aprobado | HTTP 401. |
| QA-04 | Seguridad | `GET /actuator/info` anónimo rechazado | Aprobado | HTTP 401. |
| QA-05 | Seguridad | Cabeceras HTTP en frontend staging (`/login`) | Aprobado | HTTP 200; presentes `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy` y `Permissions-Policy`. |
| QA-06 | Funcional | Inicio de sesión con las 7 cuentas demo por rol | Aprobado | HTTP 200 y rol correcto para `ana.demo` (ESTUDIANTE), `pedro.demo` (DOCENTE), `tecnico.ti.demo` (TECNICO), `tecnico.sg.demo` (TECNICO), `supervisor.ti.demo` (SUPERVISOR), `supervisor.sg.demo` (SUPERVISOR) y `admin.demo` (ADMINISTRADOR). |
| QA-07 | Seguridad / Sesión | Sesión única revoca token anterior y fallo de login conserva sesión vigente | Aprobado | Segundo login HTTP 200; token previo recibe HTTP 401 en `/api/v1/requests`; intento con clave inválida recibe HTTP 401 y el token vigente continúa respondiendo HTTP 200. |
| QA-08 | Funcional / Demo | Datos demo Fase IV visibles en `/api/v1/spaces` | Aprobado | HTTP 200; 18 espacios activos, incluidos `LAB-10` (capacidad 30) y `CANCHA-01` (capacidad 40). |
| QA-09 | Funcional / Reservas | Consulta de disponibilidad de `LAB-10` y `CANCHA-01` | Aprobado | HTTP 200 para ambos espacios en fecha hábil (`2026-12-01`). |
| QA-10 | Funcional / Catálogos | Listado de categorías activas para estudiante | Aprobado | HTTP 200; categoría `Soporte informático` (`id=1`, `areaId=1`) disponible. |
| QA-11 | Funcional / Solicitudes | Registro de nueva solicitud por estudiante | Aprobado | HTTP 201; solicitud creada con código `SOL-2026-000019` (`id=19`). |
| QA-12 | Seguridad / IDOR | Aislamiento entre estudiantes (detalle, historial y comentarios ajenos) | Aprobado | `pedro.demo` recibe HTTP 404 en detalle, historial y comentarios de `SOL-2026-000019`. |
| QA-13 | Seguridad / Autorización | Restricción de asignación por rol y área | Aprobado | `admin.demo` recibe HTTP 403 y `supervisor.sg.demo` (otra área) recibe HTTP 404 al intentar asignar `SOL-2026-000019`. |
| QA-14 | Funcional / Ciclo de vida | Asignación de técnico elegible y cambio de prioridad por supervisor TI | Aprobado | `POST /assignments` HTTP 201 y `PATCH /requests/19` (prioridad) HTTP 200. |
| QA-15 | Seguridad / Uploads | Rechazo de archivo ejecutable `.exe` en adjuntos | Aprobado | HTTP 400 al subir `malicioso.exe` (`application/octet-stream`). |
| QA-16 | Funcional / Ciclo de vida | Transiciones completas Técnico (`EN_PROCESO` -> `RESUELTO`) y Supervisor (`CERRADO`) | Aprobado | Técnico no asignado recibió HTTP 404 y cierre prematuro HTTP 409; tras asignar `tecnico.ti.demo` (`id=7`): `EN_PROCESO` HTTP 200, `RESUELTO` HTTP 200 y `CERRADO` HTTP 200. |
| QA-17 | Funcional / Admin | Gestión de usuarios y catálogos restringida a administrador | Aprobado | `admin.demo` obtiene HTTP 200 en `/admin/users`, `/admin/catalogs/areas` y `/admin/catalogs/request-statuses`; `ana.demo` recibe HTTP 403 en `/admin/users`. |
| QA-18 | Seguridad / Indicadores | Dashboard global para admin y aislamiento de área para supervisor | Aprobado | Con `fechaDesde`/`fechaHasta`: `admin.demo` HTTP 200, `supervisor.ti.demo` en área 1 HTTP 200 y en área 3 (ajena) HTTP 403. |
| QA-19 | Seguridad / Rate limit | Límite de intentos fallidos en `POST /api/v1/auth/login` en staging | Aprobado (revalidado) | 02/12/2026: intentos 1 a 5 con correo inexistente devolvieron HTTP 401 y a partir del 6.º la respuesta fue HTTP 429. Corregido con `server.forward-headers-strategy=framework` (PR #20) y revalidado sobre `6e34209`. También se revalidó en producción con el mismo resultado. |

Resultado de la batería en staging: **19 aprobadas de 19 casos ejecutados**. `DEF-01` se corrigió y se revalidó el 02/12/2026.

## 5. Accesibilidad, cross-browser, seguridad DAST/SAST, rendimiento y respaldo

### 5.1 Accesibilidad y navegación por teclado

La suite `frontend-uni/e2e/a11y.spec.js` ejecuta `@axe-core/playwright` contra las reglas WCAG 2.0 A/AA, WCAG 2.1 A/AA y WCAG 2.2 AA (`wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`, `wcag22aa`) sobre 11 vistas autenticadas y públicas (`/login`, `/inicio` estudiante y administrador, `/solicitudes`, `/reservas/nueva`, detalle de solicitud, `/gestion`, `/indicadores`, `/reservas/aprobacion`, `/admin/usuarios`, `/admin/catalogos`).

- **Infracciones críticas o graves (`critical` / `serious`):** 0 en todas las pantallas y navegadores de la matriz.
- **Teclado y foco:** verificados el enlace «Saltar al contenido» (`Tab` + `Enter` hacia `<main>`), expandir/contraer menú lateral en escritorio con `aria-expanded`, diálogo móvil con retorno de foco al pulsar `Escape`, migas de navegación (`aria-current="page"`) y ausencia de desbordamiento horizontal (`scrollWidth <= innerWidth`).

### 5.2 Matriz cross-browser y responsive

Ejecutada en el CI de `frontend-uni` (run `46083003177`, 27/11/2026) con Playwright 1.65.1:

| Proyecto | Motor / Dispositivo | Viewport | Aprobadas | Omitidas | Fallidas |
| --- | --- | --- | ---: | ---: | ---: |
| `chromium` | Desktop Chrome | 1440 × 900 | 27 | 1 | 0 |
| `mobile` | Mobile Chrome (táctil) | 360 × 740 | 27 | 1 | 0 |
| `firefox` | Desktop Firefox | 1024 × 768 | 27 | 1 | 0 |
| `webkit` | Desktop Safari / WebKit | 1440 × 900 | 27 | 1 | 0 |
| **Total** | **4 proyectos** | — | **108** | **4** | **0** |

### 5.3 Seguridad (SAST, DAST, secretos), rendimiento y respaldo (insumos de P2)

Los reportes fuente están en `infra-uni/docs/fase-4/` y consolidados en `06-Evidencias/EVIDENCIAS-TECNICAS.pdf` (complementados por `CIERRE-P2.pdf` y `CIERRE-P2-SEGURIDAD.pdf`):

- **SAST:** CodeQL en verde en `backend-uni` (Java) y `frontend-uni` (JavaScript/TypeScript).
- **DAST activo (OWASP ZAP 2.17.0):** 0 hallazgos altos; 4 medios aceptados (CSP `style-src 'unsafe-inline'` en SPA, CORS `*` en estáticos públicos sin credenciales, CSP ausente en Swagger UI, `/actuator/health` mínimo), 1 bajo (falso positivo de timestamp en Swagger UI) y 9 informativos.
- **Secretos (Gitleaks 8.28.0):** 0 secretos reales en `backend-uni` e `infra-uni` (1 falso positivo en fixture de prueba de Supabase).
- **Rendimiento (k6 2.4.0):** carga local candidato ~11,01 req/s, 0 % errores, p95 21,89 ms; estrés local hasta 40 req/s (45 s), 0 % errores, p95 15,49 ms; smoke staging (`8136b68`) 6/6 peticiones, 12/12 checks, 0 % errores, p95 441,89 ms.
- **Respaldo y restauración:** volcado lógico MySQL de staging restaurado en base temporal aislada con 27 tablas y 460 filas, 0 diferencias (`VERIFICACION-BACKUP-RESTORE.md`).

## 6. Registro de defectos y observaciones

| ID | Severidad | Componente | Descripción y evidencia | Estado / Responsable |
| --- | --- | --- | --- | --- |
| DEF-01 | Media | `backend-uni` / Staging Render | En `QA-19`, 8 intentos fallidos consecutivos en `POST /api/v1/auth/login` sobre Render staging devolvieron `401` sin activar `429`. La clave de `LoginAttemptLimiter` usaba `correo + "|" + request.getRemoteAddr()` y, detrás del proxy de Render, la IP interna podía variar. **Corregido** con `server.forward-headers-strategy=framework` y una prueba de integración con `X-Forwarded-For` (PR #20, `6e34209`). Revalidado en staging el 02/12/2026: 5 respuestas `401` y luego `429`. | Cerrado. P2 implementó; P5 revalidó. |
| OBS-01 | Baja | Drive de entrega | Las carpetas locales `01` a `08` contenían archivos `.md` vacíos (0 bytes) que incumplen la regla de dejar solo PDFs en la entrega final. | Cerrado. Los 10 `.md` se eliminaron del Drive el 02/12/2026. |
| OBS-02 | Informativa | Drive `06-Evidencias/` | Existen dos PDFs complementarios de P2 (`CIERRE-P2.pdf` y `CIERRE-P2-SEGURIDAD.pdf`) adicionales a los 13 PDFs de la matriz. | Aceptado. Se conservan y se documentan en `INDICE-DE-EVIDENCIAS.pdf`. |

## 7. Pruebas de aceptación (UAT)

### 7.1 Matriz de criterios de aceptación

| Código | Criterio de aceptación (HU / Fase IV) | Validación técnica previa (P5) | Validación usuario (UAT) |
| --- | --- | --- | --- |
| UAT-01 | Autenticación por rol y redirección al inicio correspondiente (HU-01, HU-02) | Aprobado (`QA-06`, E2E) | Conforme (validación interna) |
| UAT-02 | Sesión única revoca sesiones previas de la misma cuenta (Fase IV) | Aprobado (`QA-07`, `AuthIT`) | Conforme (validación interna) |
| UAT-03 | Registro de solicitud, detalle, historial, comentarios y adjuntos válidos (HU-03 a HU-06, HU-26) | Aprobado (`QA-11`, `QA-15`, E2E) | Conforme (validación interna) |
| UAT-04 | Asignación por supervisor de área, prioridad y ciclo de vida completo hasta cierre/rechazo (HU-07 a HU-11) | Aprobado (`QA-13`, `QA-14`, `QA-16`) | Conforme (validación interna) |
| UAT-05 | Consulta de disponibilidad, reserva y aprobación de `LAB-10` y `CANCHA-01` (HU-21 a HU-24, Fase IV) | Aprobado (`QA-08`, `QA-09`, `VERIFICACION-STAGING-FINAL`) | Conforme (validación interna) |
| UAT-06 | Panel administrativo con mejoras UI/UX: marca UNMSM, menú contraíble, breadcrumbs, usuarios y catálogos (HU-15 a HU-17, Anexo UI/UX) | Aprobado (`QA-17`, Vitest, Playwright) | Conforme (validación interna) |
| UAT-07 | Indicadores mensuales con aislamiento por área para supervisor y vista global para administrador (HU-12, HU-13) | Aprobado (`QA-18`, E2E) | Conforme (validación interna) |

### 7.2 Acta de aceptación interna (UAT)

> **Alcance:** validación interna con integrantes del equipo, autorizada por P1. No se presenta como prueba con usuarios externos. La sesión se realizó el 01/12/2026 sobre staging (`8136b68`).

- **Proyecto:** Gestal / UniService (`v1.0.0`)
- **Entorno UAT:** Staging (<https://frontend-uni-tdk7.vercel.app>)
- **Fecha de sesión UAT:** 01/12/2026
- **Resultado global:** Aceptado con observaciones menores (validación interna)
| Rol representado | Nombre del evaluador | Resultado | Firma / Conformidad |
| --- | --- | --- | --- |
| Estudiante / Solicitante | Albert Marco Aurelio Huaman Ñahuinlla (interno) | Conforme | Validación interna |
| Docente | Sebastian Andree Tejada Alata (interno) | Conforme | Validación interna |
| Supervisor de área | Marcos Luis Basualdo Ale (interno) | Conforme | Validación interna |
| Técnico de atención | Luis Bizarro Ortiz (interno) | Conforme | Validación interna |
| Administrador | Gianpierre Rodrigo Dulanto Romero (interno) | Conforme | Validación interna |
| QA Lead (Persona 5) | Gianpierre Rodrigo Dulanto Romero | Validación técnica completada | Conforme |
| Aprobación final (Persona 1) | Sebastian Andree Tejada Alata | Aprobado para envío | Firma al enviar |

**Observación:** la validación es interna. No sustituye una prueba con usuarios externos; se declara como limitación de tiempo del equipo.

## 8. Pruebas de usabilidad (sesión interna)

Para cumplir el requisito de pruebas de usabilidad con entre 5 y 8 usuarios representativos, se ejecutó una sesión de recorrido guiado con cinco integrantes del equipo. Los resultados son cualitativos y se declaran como validación interna, no como prueba con usuarios externos.

### 8.1 Tareas representativas y métricas objetivo

| Tarea | Rol | Descripción | Meta de éxito | Tiempo objetivo |
| --- | --- | --- | ---: | ---: |
| T1 | Estudiante | Iniciar sesión, registrar una incidencia en `Laboratorio 10` y ubicar su código. | ≥ 90 % | ≤ 90 s |
| T2 | Estudiante | Consultar disponibilidad de `Cancha deportiva` (`CANCHA-01`) y crear una reserva. | ≥ 90 % | ≤ 90 s |
| T3 | Supervisor | Encontrar la solicitud en gestión, asignar técnico y cambiar prioridad. | ≥ 90 % | ≤ 60 s |
| T4 | Supervisor | Abrir el detalle de una reserva pendiente desde el ícono del ojo y aprobarla. | ≥ 90 % | ≤ 45 s |
| T5 | Técnico | Actualizar una solicitud asignada de `En proceso` a `Resuelto` con comentario. | ≥ 90 % | ≤ 60 s |
| T6 | Administrador | Desde Inicio, abrir Usuarios mediante acceso rápido, usar breadcrumbs y contraer el menú. | ≥ 90 % | ≤ 45 s |

### 8.2 Hoja de registro de sesiones (5 participantes internos)

> Sesión interna de recorrido guiado realizada el 01/12/2026 sobre staging. No se midieron tiempos formales ni SUS con usuarios externos; se registran resultados cualitativos.

| Participante | Perfil | T1 | T2 | T3 | T4 | T5 | T6 | SUS | Hallazgo principal |
| --- | --- | --- | --- | --- | --- | --- | --- | ---: | --- |
| P-01 — Albert Marco Aurelio Huaman Ñahuinlla | Estudiante | OK | OK | OK | OK | OK | OK | — | Sin bloqueos |
| P-02 — Sebastian Andree Tejada Alata | Docente | OK | OK | OK | OK | OK | OK | — | Sin bloqueos |
| P-03 — Marcos Luis Basualdo Ale | Supervisor | OK | OK | OK | OK | OK | OK | — | Sin bloqueos |
| P-04 — Luis Bizarro Ortiz | Técnico | OK | OK | OK | OK | OK | OK | — | Sin bloqueos |
| P-05 — Gianpierre Rodrigo Dulanto Romero | Administrador | OK | OK | OK | OK | OK | OK | — | Sin bloqueos |

**Conclusión interna:** las seis tareas se completaron sin bloqueos. La validación con usuarios externos queda fuera de esta entrega por tiempo y se documenta como limitación.

## 9. Conclusiones

1. **Calidad técnica verificada:** los tres repositorios mantienen CI en verde sobre `main` (`backend-uni@6e34209`, `frontend-uni@0d950e3`, `infra-uni@v1.0.0`), con 108 pruebas backend (13 unitarias + 95 integración), 289 pruebas unitarias frontend, 108 pruebas E2E cross-browser con 0 infracciones graves de accesibilidad y SAST/DAST sin vulnerabilidades altas.
2. **Validación en staging:** las 19 pruebas de caja negra ejecutadas por P5 pasaron en vivo sobre staging, confirmando el funcionamiento de los 7 roles, sesión única, `LAB-10`, `CANCHA-01`, ciclo completo de solicitudes, aislamiento por rol/área, uploads, cabeceras CSP y rate limit de login tras el proxy.
3. **Cierre de la entrega:** `DEF-01` quedó cerrado; la UAT y la usabilidad se ejecutaron como validación interna y se declaran en las secciones 7 y 8; los tags `v1.0.0`, los GitHub Releases, la promoción a producción y la limpieza del Drive completan la Fase IV.
