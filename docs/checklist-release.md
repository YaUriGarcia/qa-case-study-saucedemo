# Checklist de Release (Go / No-Go) — SauceDemo v1.0

| | |
|---|---|
| **Release** | v1.0 (versión evaluada: sitio demo en la fecha de ejecución) |
| **Fecha prevista** | 30/11/2026 |
| **Responsable de QA** | Yair Uriel García González |

---

## 1. Calidad del build

- [ ] Pipeline de CI/CD en verde — *No aplica: pruebas manuales sobre un sitio demo externo.*
- [ ] Pruebas unitarias y de integración/API aprobadas — *No aplica: este caso de estudio cubre solo pruebas manuales E2E-UI.*
- [ ] Suite de regresión ejecutada y aprobada — *No aplica: primer ciclo de ejecución, no hay una línea base previa.*
- [x] Flujos críticos E2E aprobados — *Con `standard_user` pasan los 15 casos base. Con `problem_user` fallan 3 de 6 ejecuciones (imágenes, ordenamiento y campo Last Name).*
- [ ] Cobertura mínima alcanzada — *No aplica: no se mide cobertura de código. Cobertura de requisitos: 100% (6 de 6).*

## 2. Defectos

- [ ] Sin defectos **críticos** abiertos — *No cumple: 1 abiertos (BUG-CHK-002).*
- [ ] Sin defectos **altos** abiertos (o aprobados explícitamente con workaround) — *No cumple: 7 abiertos, sin workaround.*
- [x] Defectos conocidos documentados — *10 defectos registrados como [Issues](https://github.com/YaUriGarcia/qa-case-study-saucedemo/issues) y listados en el reporte de ejecución.*

## 3. Pruebas específicas

- [x] Smoke test aprobado — *Casos de tipo Smoke (TC-LGN-001 y TC-INV-001) aprobados con `standard_user` en el sitio demo. No existe un entorno Staging separado.*
- [x] Pruebas exploratorias realizadas en funcionalidades de alto riesgo — *Sesión [EXP-CHK-001](../tests/sesion-exploratoria.md) sobre el flujo de compra. Detectó los 2 defectos generales.*
- [ ] Pruebas de performance básicas aprobadas — *No aplica: fuera del alcance del plan.*
- [ ] Análisis de seguridad (SAST/DAST/SCA) sin hallazgos críticos — *No aplica: fuera del alcance del plan.*
- [ ] UAT aprobado por el negocio — *No aplica: caso de estudio sin cliente ni área de negocio.*

## 4. Documentación

- [x] Casos de prueba actualizados — *15 casos base y 6 ejecuciones adicionales, con resultado real y estado.*
- [x] Reporte de ejecución entregado ([`reporte-ejecucion.md`](../reportes/reporte-ejecucion.md))
- [ ] Notas de la versión (release notes) listas — *No aplica: el sitio demo no publica versiones propias.*

## 5. Despliegue y contingencia

- [ ] Plan de despliegue revisado — *No aplica: SauceDemo es un sitio externo que no se despliega en este caso de estudio.*
- [ ] Plan de **rollback** definido y probado — *No aplica.*
- [ ] Smoke test post-despliegue preparado — *No aplica.*
- [ ] Monitoreo y alertas verificados — *No aplica.*

## 6. Decisión

- [ ] **GO:** liberar.
- [ ] **GO con reservas:** liberar con riesgos aceptados y monitoreo reforzado.
- [x] **NO-GO:** no liberar.

**Justificación:**
Aunque los 15 casos base pasaron con `standard_user`, hay 2 defectos críticos y 6 altos abiertos. Dos de ellos son generales y afectan a cualquier usuario: BUG-CAR-001 (Alta), que permite completar compras con el carrito vacío, y BUG-CAR-002 (Crítica), que mantiene el carrito al cambiar de usuario. Los demás dependen de `error_user` o `problem_user`. Se requiere corregir los dos defectos generales y agregar casos formales para ellos antes de reconsiderar la decisión.

| Rol | Nombre | Decisión | Fecha |
|---|---|---|---|
| QA | Yair Uriel García González | NO-GO | 30/11/2026 |
| Dev Lead | — *(no aplica en este caso de estudio)* | — | — |
| Product Owner | — *(no aplica en este caso de estudio)* | — | — |