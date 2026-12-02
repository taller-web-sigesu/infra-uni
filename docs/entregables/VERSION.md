# Versión definitiva — Gestal / UniService

| Campo | Valor |
| :---- | :---- |
| Sistema | Sistema Web Inteligente para la Gestión Integral de Servicios Universitarios (Gestal / UniService) |
| Versión | **`v1.0.0`**: release final de la Fase IV |
| Versión anterior | `v1.0.0-rc.2`: Release Candidate de la Fase III, 16/11/2026 |
| Fecha del documento | 02/12/2026 |
| Curso | Taller de construcción de software web, 2026-II, UNMSM, FISI |
| Profesor | Candela Arce, David Felix |
| Equipo | Grupo 3 |
| Organización GitHub | [taller-web-sigesu](https://github.com/taller-web-sigesu) |

## 1. Responsables

Integrantes del Grupo 3:

| Integrante |
| :---- |
| Sebastian Andree Tejeda Alata (líder) |
| Marcos Luis Basualdo Ale |
| Bizarro Ortiz Luis Junior Alfredo |
| Gianpierre Rodrigo Dulanto Romero |
| Albert Marco Aurelio Huaman Ñahuinlla |

## 2. Repositorios y commits

Cada repositorio tiene su propio tag `v1.0.0`. El tag apunta al último commit de `main` de ese repositorio y se crea después de que el equipo complete la verificación final.

| Repositorio | URL | Tag RC (histórico) | Commit RC.2 | Commit `v1.0.0` |
| :---- | :---- | :---- | :---- | :---- |
| `backend-uni` | <https://github.com/taller-web-sigesu/backend-uni> | `v1.0.0-rc.2` | `b00e92b` | `6e34209` |
| `frontend-uni` | <https://github.com/taller-web-sigesu/frontend-uni> | `v1.0.0-rc.2` | `a7f9469` | `0d950e3` |
| `infra-uni` | <https://github.com/taller-web-sigesu/infra-uni> | `v1.0.0-rc.2` | `8672ed6` | tag `v1.0.0` |

> **Commit del tag `v1.0.0`.** Los tags se crearon el 02/12/2026 sobre `main`. En `backend-uni` y `frontend-uni` el SHA es el indicado; en `infra-uni` el tag apunta al commit que contiene esta versión de los documentos y su SHA se muestra en el GitHub Release. Los tres releases están publicados:
>
> - <https://github.com/taller-web-sigesu/backend-uni/releases/tag/v1.0.0>
> - <https://github.com/taller-web-sigesu/frontend-uni/releases/tag/v1.0.0>
> - <https://github.com/taller-web-sigesu/infra-uni/releases/tag/v1.0.0>

## 3. Componentes y versiones tecnológicas

| Componente | Tecnología | Versión |
| :---- | :---- | :---- |
| Frontend | React + Vite + React Router | React 19.3.0, Vite 8.3.5, React Router 7 |
| Backend | Java + Spring Boot (monolito modular) | Java 21, Spring Boot 4.1.2, Maven 3.9.16 |
| Base de datos | MySQL + Flyway | MySQL 8.4.13 |
| Observabilidad | Micrometer/Prometheus, OpenTelemetry, Tempo, Grafana | Pila en `backend-uni/observability/` |
| Pruebas | JUnit 5, Testcontainers, Vitest, Playwright, k6, OWASP ZAP, Gitleaks | k6 2.4.0, ZAP 2.17.0, Gitleaks 8.28.0 |
| Contenedores | Docker Compose (local), imagen Docker del backend | Compose v2 |

## 4. Entornos publicados

| Entorno | Frontend | Backend | Rama |
| :---- | :---- | :---- | :---- |
| Staging | <https://frontend-uni-tdk7.vercel.app> | <https://uniservice-backend-staging.onrender.com> | `main` |
| Producción | <https://frontend-uni-wx9m.vercel.app> | <https://uniservice-backend-prod.onrender.com> | `production` |
| Local | <http://localhost:3000> | <http://localhost:8080> | Cualquiera (Docker Compose) |

Smoke de producción verificado el 02/12/2026: backend `health`/`status` en 200, frontend `/login` en 200, cabecera CSP activa y rate limit de login operativo (5 respuestas `401` y luego `429`).

## 5. Historial de versiones

| Versión | Fecha | Hito |
| :---- | :---- | :---- |
| `v1.0.0-rc.1` | 14/11/2026 | Primer Release Candidate de la Fase III. |
| `v1.0.0-rc.2` | 16/11/2026 | Release Candidate final de la Fase III: API documentada, nube, CI/CD y seguridad. |
| `v1.0.0` | 02/12/2026 | Release final de la Fase IV: sesión única, datos demo, observabilidad, seguridad, rendimiento, UI/UX y documentación. |

## 6. Política de versiones

- `v1.0.0-rc.1` y `v1.0.0-rc.2` se conservan como histórico.
- Un tag publicado no se mueve ni se reutiliza. Un cambio posterior a `v1.0.0` se publica como `v1.0.1`.
- Se eliminaron los tags `v1.0.0` antiguos (`c8fe871`, `9d88468` y `67475d8`). No existe ningún `v1.0.0` que apunte a esos commits.

## 7. Documentos relacionados

- `RELEASE-NOTES.pdf`: cambios, correcciones y limitaciones de esta versión.
- `GUIA-DEL-REPOSITORIO.pdf`: estructura, ramas y procedimiento de etiquetado.
- `INFORME-DE-PRUEBAS.pdf`: resultados de QA, UAT interna y usabilidad.
