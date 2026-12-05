# Revisión de arquitectura y código — cierre `v1.0.0`

**Fecha:** 03/12/2026  
**Alcance:** revisión interna del release final `v1.0.0` de Gestal / UniService.  
**Commits revisados:** `backend-uni@6e34209`, `frontend-uni@0d950e3`, `infra-uni@17b07f9` (documentación) y `docs/fase-4-cierre-final` (ajustes de cierre).  
**Tipo:** revisión interna del equipo, no auditoría externa.

## 1. Participantes

| Rol en la revisión | Integrante |
| --- | --- |
| Líder / arquitectura | Sebastian Andree Tejada Alata |
| Backend / infraestructura | Luis Bizarro Ortiz |
| Frontend / UI | Albert Marco Aurelio Huaman Ñahuinlla |
| QA / pruebas | Gianpierre Rodrigo Dulanto Romero |
| Producto / alcance | Marcos Luis Basualdo Ale |

## 2. Checklist

| Tema | Verificación | Resultado |
| --- | --- | --- |
| Arquitectura | Monolito modular, límites por módulo, dependencias y responsabilidades | ✅ Sin bloqueos |
| Capas | Controladores, servicios, DTO, repositorios y acceso a datos | ✅ Sin bloqueos |
| Transacciones | Sesión única, asignación, cambios de estado e historial | ✅ Probado con concurrencia |
| Patrones | Repository, Service, DTO, Policy, Filter y mapper | ✅ Documentado en `BACKEND-DISENIO.md` |
| Seguridad | JWT + refresh, RBAC, control por recurso, rate limit, CSP, uploads y descargas firmadas | ✅ Sin hallazgos altos |
| Manejo de errores | `application/problem+json`, códigos 400/401/403/404/409/429/500 | ✅ Revisado |
| Hardcode y secretos | Sin credenciales reales; variables de entorno y GitHub Secrets | 🟡 Fallbacks locales documentados; Swagger público aceptado para demo |
| Base de datos | Flyway, claves, índices, restricciones y migraciones demo | ✅ Revisado |
| Documentación | Informe final, manual técnico, OpenAPI, ADR y guía de repositorio | ✅ Revisado |
| Escenarios | 29 HU, BDD, matriz HU → prueba, QA de caja negra y E2E | ✅ Revisado |
| Pruebas | 13 unitarias + 95 integración, 289 Vitest, 108 E2E, axe | ✅ CI en verde |
| Operación | Backups, rollback, observabilidad y healthchecks | 🟡 Pila completa local; staging con health/métricas |

## 3. Excepciones y límites declarados

No se encontraron bloqueos de arquitectura ni de código. Se mantienen las siguientes limitaciones, ya documentadas en el informe final y en la presentación:

1. **UAT y usabilidad internas:** cinco integrantes del equipo; no usuarios externos.
2. **Observabilidad completa en local:** staging expone health y métricas protegidas; la pila Grafana/Prometheus/Tempo no se despliega en Render free.
3. **Evidencias en almacenamiento temporal:** Supabase Storage queda como evolución.
4. **Swagger/OpenAPI público:** decisión de demo; restringible por entorno o rol.
5. **Estrés hasta 40 req/s:** no se alcanzó el punto de quiebre en el entorno local; se reporta el límite.
6. **Algunos merges finales con bypass administrativo:** se compensó con CI, PRs y revisión posterior; queda registrado como excepción de proceso.

## 4. Conclusión

La revisión interna no encontró defectos bloqueantes para la sustentación. El release `v1.0.0` se considera **apto para la defensa**, con las limitaciones anteriores declaradas y sin presentarlas como funcionalidades completas.

**Firma de revisión:** los participantes registrados arriba aprueban esta acta para el cierre del curso.
