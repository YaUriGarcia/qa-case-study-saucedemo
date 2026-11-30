# Reporte de Ejecución de Pruebas — SauceDemo

| | |
|---|---|
| **Ciclo** | Ciclo 1 — Primera ejecución |
| **Fecha de Ejecución** | 20/11/2026 y 30/11/2026 |
| **Ejecutado por** | Yair Uriel García González |
| **Entorno** | https://www.saucedemo.com · Google Chrome v158.0.8127.37 · Windows 11 |
| **Plan de pruebas** | [plan-pruebas.md](../docs/plan-pruebas.md) |

---

## 1. Resumen Ejecutivo

Se ejecutaron los 15 casos base con `standard_user` (15 Passed, 0 Failed) y 6 ejecuciones adicionales con `problem_user` (3 Passed, 3 Failed), además de una sesión exploratoria de 10 minutos con `error_user`. En total se reportaron **10 defectos** (2 Críticos, 6 Altos y 2 Medios). Ocho dependen del usuario de prueba (`error_user` o `problem_user`), pero dos son generales y afectan a cualquier usuario: el sistema permite completar una compra con el carrito vacío y el carrito persiste al cambiar de usuario. Ningún caso base detectó esos dos defectos, lo que revela una brecha de cobertura. **Recomendación: No Apto para release.**

## 2. Alcance de la ejecución

- **Probado:** login (credenciales válidas, inválidas, vacías y usuario bloqueado), inventario (detalle de producto y ordenamiento), carrito (agregar y quitar), checkout (compra completa y campos obligatorios), con `standard_user` y `problem_user`. Sesión exploratoria con `error_user` ([EXP-CHK-001](../tests/sesion-exploratoria.md)).
- **No probado:** `performance_glitch_user` y `visual_user`; otros navegadores (Firefox, Safari, Edge); dispositivos móviles; pruebas de carga o rendimiento; carrito vacío y estado del carrito entre usuarios como casos formales (solo se cubrieron de forma exploratoria).

## 3. Métricas de Ejecución

### Casos base (`standard_user`)

| Métrica | Cantidad |
|---|---|
| Casos totales planificados | 15 |
| Casos ejecutados | 15 |
| **Passed** | 15 |
| **Failed** | 0 |
| **Blocked** | 0 |
| **Skipped** | 0 |
| **% de éxito** (Passed ÷ ejecutados) | 100% |
| **% de cobertura de requisitos** | 100% (6 de 6 requisitos con al menos un caso) |

### Ejecuciones adicionales (`problem_user`)

| Métrica | Cantidad |
|---|---|
| Planificadas | 6 |
| Ejecutadas | 6 |
| Passed | 3 |
| Failed | 3 |
| Blocked | 0 |
| % de éxito | 50% |

### Defectos por severidad

| Severidad | Abiertos | Cerrados |
|---|---|---|
| Crítica | 1 | 0 |
| Alta | 7 | 0 |
| Media | 2 | 0 |
| Baja | 0 | 0 |
| **Total** | **10** | **0** |

*Todos permanecen abiertos porque SauceDemo es un sitio demo externo y no se corrigen defectos en este ciclo.*

### Defectos por alcance

| Alcance | Cantidad | Bugs |
|---|---|---|
| General (afecta a cualquier usuario) | 2 | BUG-CAR-001, BUG-CAR-002 |
| Específico de `error_user` | 5 | BUG-INV-001, BUG-INV-002, BUG-INV-003, BUG-CHK-001, BUG-CHK-002 |
| Específico de `problem_user` | 3 | BUG-INV-004, BUG-INV-005, BUG-CHK-003 |

## 4. Detalle de la Ejecución

### Casos base (`standard_user`)

| ID Caso | Módulo | Descripción breve | Resultado | Bug Asociado |
|---|---|---|---|---|
| TC-LGN-001 | Login | Login exitoso | Passed | — |
| TC-LGN-002 | Login | Usuario bloqueado | Passed | — |
| TC-LGN-003 | Login | Contraseña incorrecta | Passed | — |
| TC-LGN-004 | Login | Usuario vacío | Passed | — |
| TC-LGN-005 | Login | Contraseña vacía | Passed | — |
| TC-LGN-006 | Login | Usuario inexistente | Passed | — |
| TC-INV-001 | Inventario | Imagen, nombre y precio visibles | Passed | — |
| TC-INV-002 | Inventario | Ordenar por precio | Passed | — |
| TC-INV-003 | Inventario | Ordenar por nombre Z-A | Passed | — |
| TC-CAR-001 | Carrito | Agregar un producto | Passed | — |
| TC-CAR-002 | Carrito | Quitar un producto | Passed | — |
| TC-CHK-001 | Checkout | Compra completa | Passed | — |
| TC-CHK-002 | Checkout | Apellido vacío | Passed | — |
| TC-CHK-003 | Checkout | Nombre vacío | Passed | — |
| TC-CHK-004 | Checkout | Código postal vacío | Passed | — |

### Ejecuciones adicionales (`problem_user`)

| Caso base | Resultado | Bug Asociado |
|---|---|---|
| TC-INV-001 | Failed | BUG-INV-004 |
| TC-INV-002 | Failed | BUG-INV-005 |
| TC-CAR-001 | Passed | — |
| TC-CAR-002 | Passed | — |
| TC-CHK-001 | Failed | BUG-CHK-003 |
| TC-CHK-002 | Passed | — |

## 5. Defectos Encontrados en este Ciclo

| ID Bug | Título | Severidad | Prioridad | Usuario | Alcance | Origen | Estado |
|---|---|---|---|---|---|---|---|
| BUG-CAR-002 | El carrito persiste al cambiar de usuario | Crítica | Alta | `standard_user` → otro | General | Exploratoria | Nuevo |
| BUG-CHK-002 | El botón Finish no finaliza la compra | Crítica | Alta | `error_user` | Específico | Exploratoria | Nuevo |
| BUG-CAR-001 | Checkout y compra permitidos con el carrito vacío | Alta | Alta | `standard_user` | General | Exploratoria | Nuevo |
| BUG-INV-001 | El botón Remove no quita productos desde el inventario | Alta | Alta | `error_user` | Específico | Exploratoria | Nuevo |
| BUG-INV-002 | No se pueden agregar 3 de los 6 productos | Alta | Alta | `error_user` | Específico | Exploratoria | Nuevo |
| BUG-INV-003 | El ordenamiento muestra error y no actualiza la lista | Alta | Media | `error_user` | Específico | Exploratoria | Nuevo |
| BUG-INV-005 | El ordenamiento no actualiza la lista | Alta | Media | `problem_user` | Específico | TC-INV-002 | Nuevo |
| BUG-CHK-001 | El campo Last Name no permite escritura | Alta | Alta | `error_user` | Específico | Exploratoria | Nuevo |
| BUG-INV-004 | Imágenes duplicadas en la vista de inventario | Media | Alta | `problem_user` | Específico | TC-INV-001 | Nuevo |
| BUG-CHK-003 | Last Name redirige la escritura a First Name | Media | Alta | `problem_user` | Específico | TC-CHK-001 | Nuevo |

## 6. Riesgos y Bloqueos

- **Bloqueos:** ninguno. Todos los casos se ejecutaron.
- **Riesgos:**
  - Los requisitos fueron definidos por el tester a partir del comportamiento esperado de una tienda, no por un documento oficial.
  - Los defectos específicos de `error_user` y `problem_user` provienen de usuarios con fallos intencionales y no representan el uso estándar.
  - Los casos base no cubrían el carrito vacío ni el estado del carrito entre usuarios, por lo que los dos defectos generales solo aparecieron en la sesión exploratoria.
  - Cobertura limitada a Chrome de escritorio.

## 7. Conclusión y Recomendación

- [ ] **Apto para Release:** la calidad es aceptable y no hay bloqueadores.
- [ ] **Apto con Reservas:** se puede liberar, pero se deben monitorear los bugs reportados.
- [x] **No Apto para Release:** existen bugs críticos o bloqueos que impiden el despliegue.

**Justificación:**
Aunque los 15 casos base pasaron, la sesión exploratoria reveló dos defectos que afectan a cualquier usuario: BUG-CAR-001 (Alta), que permite finalizar compras sin productos, y BUG-CAR-002 (Crítica), que mezcla el carrito entre cuentas. Además hay 2 defectos Críticos y 6 Altos abiertos en total; los que impiden completar una compra (BUG-CHK-001, BUG-CHK-002 y BUG-INV-002) son propios de `error_user`. Para cambiar la recomendación se necesita corregir BUG-CAR-001 y BUG-CAR-002, y agregar casos formales para el carrito vacío y el estado entre usuarios, de modo que se detecten en futuros ciclos.

Para la decisión final de liberación, usa el [checklist de release](../docs/checklist-release.md).