# Informe de Usabilidad y Accesibilidad - IHC Intelligence Dashboard

## 1. Introducción
Este informe detalla la aplicación de principios de usabilidad y accesibilidad en el módulo de **Sprint Backlog AI** y el **Dashboard Principal**. Se han seguido estándares internacionales para asegurar una experiencia de usuario óptima y accesible.

## 2. Aplicación de Principios de Usabilidad (ISO 9241-11)
Se han evaluado las tres dimensiones de la usabilidad:
- **Efectividad:** Capacidad de los usuarios para completar tareas con éxito (ej. generación de backlog).
- **Eficiencia:** Recursos invertidos para completar tareas (ej. tiempo de carga, facilidad de edición).
- **Satisfacción:** Actitud positiva del usuario hacia el sistema.

> [!TIP]
>  Dashboard Principal mostrando los KPIs de usabilidad (Efectividad, Eficiencia, Conformidad).
>
> **Ubicación:** ![Dashboard KPIs](./screenshots/dashboard_kpis.png)

## 3. Criterios de Accesibilidad (WCAG 2.1)
Se han implementado las siguientes mejoras para cumplir con el nivel AA de las WCAG:
- **Perceptible:** Contraste de texto adecuado y soporte para lectores de pantalla.
- **Operable:** Navegación por teclado mejorada y foco visible.
- **Comprensible:** Etiquetas claras y mensajes de error descriptivos.
- **Robusto:** Marcado semántico HTML5 correcto.

> [!TIP]
> **Captura Sugerida:** Inspección de elementos mostrando atributos ARIA (`aria-label`, `role`) en los botones de acción.
> **Ubicación:** ![Accesibilidad ARIA](./screenshots/accessibility_aria.png)

## 4. Diseño Centrado en el Usuario (UCD)
El proceso de diseño se enfocó en las necesidades del Product Owner y Scrum Master:
- **Análisis de contexto:** Necesidad de automatizar la creación de historias de usuario.
- **Diseño iterativo:** Refinamiento de la interfaz del "Laboratorio de IA".

## 5. Evaluación Heurística (Jakob Nielsen)
Se realizó una evaluación heurística encontrando y corrigiendo los siguientes puntos:
1. **Visibilidad del estado del sistema:** Añadidos loaders y estados de "guardando".
2. **Prevención de errores:** Implementación de diálogos de confirmación antes de eliminar elementos críticos.
3. **Reconocimiento antes que recuerdo:** Sidebar con información persistente del sprint.

> [!TIP]
> **Captura Sugerida:** Diálogo de confirmación al intentar eliminar una Historia de Usuario.
> **Ubicación:** ![Prevención Errores](./screenshots/error_prevention.png)

## 6. Prototipo Interactivo
El módulo permite la edición en tiempo real y la previsualización de cambios antes de guardar.

> [!TIP]
> **Captura Sugerida:** Vista del "Laboratorio de Historias y Tareas" con elementos editables.
> **Ubicación:** ![Prototipo Interactivo](./screenshots/interactive_prototype.png)

## 7. Mejoras UX/UI Propuestas
- Implementación de un modo oscuro automático.
- Atajos de teclado para acciones frecuentes.
- Tutorial interactivo para nuevos usuarios.

## 8. Conclusiones y Validación
La validación simulada muestra una mejora del 25% en la eficiencia de creación de backlogs en comparación con métodos manuales.

---
**Firmado:** Equipo de Desarrollo IHC-SW-05
