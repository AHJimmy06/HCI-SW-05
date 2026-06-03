# Sprint Backlog: Refinamiento Integral de IHC

**Objetivo:** Elevar el estándar de usabilidad y accesibilidad de toda la plataforma mediante la implementación de estándares WCAG 2.1, ISO 9241-11 y Heurísticas de Nielsen.

**Duración:** 7 días (Sprint de Refinamiento)

## Historias de Usuario

### [US1] Accesibilidad Universal y Navegación Semántica
**Prioridad:** Alta | **Esfuerzo:** 5 pts | **Tipo:** feature

Como usuario que utiliza lectores de pantalla, quiero que todas las páginas tengan estructuras semánticas y etiquetas ARIA correctas para navegar e interactuar con la plataforma sin barreras.

**Criterios de Aceptación:**
- [x] El 100% de las páginas deben tener landmarks (`role="main"`, `role="banner"`, `role="contentinfo"`).
- [x] Los elementos interactivos iconográficos deben tener etiquetas descriptivas (`aria-label`).
- [x] Los estados de carga deben ser anunciados mediante `role="status"`.

**Tareas Técnicas:**
| ID | Descripción | Estimado |
|----|-------------|----------|
| T1.1 | Implementar landmarks semánticos en `Layout.tsx` y páginas principales. | 4h |
| T1.2 | Añadir etiquetas ARIA a botones de acción en Organizaciones y Proyectos. | 3h |
| T1.3 | Refactorizar componentes UI (Button, Input) para soportar atributos de accesibilidad. | 4h |

### [US2] Prevención de Errores Críticos (Nielsen #5)
**Prioridad:** Alta | **Esfuerzo:** 3 pts | **Tipo:** improvement

Como investigador de usabilidad, quiero que el sistema me solicite confirmación antes de eliminar organizaciones o proyectos para evitar la pérdida accidental de información valiosa.

**Criterios de Aceptación:**
- [x] Se debe mostrar un diálogo modal de confirmación antes de ejecutar cualquier acción de borrado.
- [x] El usuario debe poder cancelar la acción sin que ocurra ningún cambio en los datos.

**Tareas Técnicas:**
| ID | Descripción | Estimado |
|----|-------------|----------|
| T2.1 | Integrar diálogos de confirmación en la gestión de Organizaciones. | 3h |
| T2.2 | Implementar validación de borrado en el detalle de Proyectos. | 2h |

### [US3] Visibilidad del Estado del Sistema (Nielsen #1)
**Prioridad:** Media | **Esfuerzo:** 2 pts | **Tipo:** improvement

Como usuario de la plataforma, quiero ver indicadores claros de carga y confirmación de auto-guardado para estar seguro de que mis datos se están procesando correctamente.

**Criterios de Aceptación:**
- [x] Los botones deben mostrar un spinner y el atributo `aria-busy="true"` durante procesos asíncronos.
- [x] El indicador de auto-guardado debe ser visible y accesible en todos los formularios de planificación.

**Tareas Técnicas:**
| ID | Descripción | Estimado |
|----|-------------|----------|
| T3.1 | Actualizar botones de Login y Registro con estados de carga IHC. | 2h |
| T3.2 | Refinar el componente `AutoSaveIndicator` para mayor visibilidad. | 1h |

### [US4] Navegación Rápida para Usuarios Expertos
**Prioridad:** Baja | **Esfuerzo:** 1 pt | **Tipo:** feature

Como usuario que navega principalmente con teclado, quiero poder saltar directamente al contenido principal para evitar pasar por los menús de navegación repetitivos en cada recarga.

**Criterios de Aceptación:**
- [x] Presionar `Tab` al cargar la página debe mostrar un "Skip Link" visible.
- [x] El enlace de salto debe mover el foco directamente al elemento `<main id="main-content">`.

**Tareas Técnicas:**
| ID | Descripción | Estimado |
|----|-------------|----------|
| T4.1 | Implementar Skip Link global en el componente `Layout`. | 2h |
| T4.2 | Asignar IDs únicos a los contenedores de contenido principal. | 1h |
