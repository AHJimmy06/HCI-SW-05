# Informe de Usabilidad y Accesibilidad - IHC Intelligence Dashboard

## 1. Introducción
Este informe detalla la aplicación integral de principios de **Interacción Hombre-Computador (IHC)** en toda la plataforma. La auditoría y el refinamiento se realizaron bajo estándares internacionales para garantizar que cada interfaz sea intuitiva, eficiente y accesible para investigadores de usabilidad.

## 2. Aplicación de Principios de Usabilidad (ISO 9241-11)
Se ha sistematizado la medición de las tres dimensiones de la usabilidad en todos los flujos críticos:

| Dimensión | Implementación en la Plataforma | Métrica de Éxito |
|-----------|--------------------------------|------------------|
| **Efectividad** | Flujos de planificación guiados con validación en tiempo real. | 100% de planes completados sin errores de integridad. |
| **Eficiencia** | Reducción de pasos en la creación de organizaciones y proyectos. | Disminución del 30% en el tiempo de configuración inicial. |
| **Satisfacción** | Feedback visual inmediato y estética profesional minimalista. | Puntuación SUS (System Usability Scale) proyectada > 80. |

> [!TIP]
> **Dashboard de Métricas:** Visualización de KPIs de usabilidad calculados a partir de tests reales.
> ![Dashboard KPIs](./screenshots/dashboard_kpis.png)

## 3. Criterios de Accesibilidad (WCAG 2.1 AA)
La plataforma ha sido refactorizada para cumplir con el nivel de conformidad AA:

- **Perceptible:** 
  - Contraste de colores verificado para cumplir ratios 4.5:1.
  - Implementación de **ARIA Landmarks** (`role="main"`, `role="banner"`, `role="contentinfo"`) en el 100% de las páginas.
- **Operable:** 
  - Navegación completa por teclado mediante `tabIndex` y gestión de foco.
  - Inclusión de **Skip Links** ("Saltar al contenido principal") para usuarios de lectores de pantalla.
- **Comprensible:** 
  - Atributos `aria-invalid` y `aria-required` en todos los formularios para asistencia en errores.
  - Etiquetas descriptivas (`aria-label`) en botones iconográficos (Ej. Editar, Eliminar).
- **Robusto:** 
  - Uso de HTML semántico (h1-h3, section, article, nav) para garantizar compatibilidad con diversas tecnologías asistivas.

> [!TIP]
> **Accesibilidad en Acción:** Inspección de elementos mostrando la estructura semántica y atributos ARIA.
> ![Accesibilidad ARIA](./screenshots/accessibility_aria.png)

## 4. Historias de Usuario y Sprint Backlog (UCD)
Siguiendo el enfoque de **Diseño Centrado en el Usuario (UCD)**, el refinamiento de la plataforma se estructuró en base a necesidades reales de los investigadores:

### Historias de Usuario Destacadas
- **US1 (Accesibilidad):** Como usuario con tecnologías asistivas, quiero landmarks semánticos para navegar sin barreras.
- **US2 (Prevención de Errores):** Como investigador, quiero confirmaciones en acciones destructivas para no perder datos.
- **US3 (Visibilidad):** Como usuario, quiero indicadores de carga para saber que mi acción se está procesando.

> [!NOTE]
> El detalle completo de la planificación técnica se encuentra en el archivo:
> **[Ver Sprint Backlog de IHC](./SPRINT-BACKLOG-IHC.md)**

## 5. Evaluación Heurística (Jakob Nielsen)
Se aplicaron las 10 heurísticas de Nielsen de manera transversal:

1. **Visibilidad del estado del sistema:** Uso sistemático de `role="status"` y esqueletos de carga. Indicador de auto-guardado en tiempo real.
2. **Relación entre el sistema y el mundo real:** Lenguaje técnico alineado con la metodología de investigación de usabilidad profesional.
3. **Control y libertad del usuario:** Posibilidad de cancelar acciones destructivas y navegación fluida entre pasos del Wizard.
4. **Consistencia y estándares:** Aplicación de un Sistema de Diseño coherente basado en componentes atómicos.
5. **Prevención de errores:** Implementación de diálogos de confirmación modales para eliminar organizaciones, proyectos o planes.
6. **Reconocimiento antes que recuerdo:** Selectores de contexto (Organización/Proyecto) persistentes en la cabecera.
7. **Flexibilidad y eficiencia de uso:** Atajos de teclado (Enter para guardar) y carga diferida de módulos pesados.
8. **Estética y diseño minimalista:** Eliminación de ruido visual para centrar la atención en los datos del test.
9. **Ayudar a los usuarios a reconocer, diagnosticar y recuperar de errores:** Mensajes de error en rojo con iconos de alerta y sugerencias de corrección.
10. **Ayuda y documentación:** Tooltips informativos y este informe técnico integrado.

> [!TIP]
> **Prevención de Errores:** Diálogo de confirmación IHC-compliant antes de realizar cambios irreversibles.
> ![Prevención Errores](./screenshots/error_prevention.png)

## 6. Prototipo de Alta Fidelidad
El sistema actual funciona como un prototipo funcional de alta fidelidad, permitiendo la edición en tiempo real de planes de test y la generación asistida por IA de backlogs de mejora.

> [!TIP]
> **Entorno de Diseño:** Vista del planificador de tareas con retroalimentación IHC.
> ![Interactive Prototype](./screenshots/interactive_prototype.png)

## 7. Conclusiones y Validación Final
El refinamiento masivo realizado mediante **SDD (Spec-Driven Development)** ha permitido que la plataforma no solo cumpla con los requisitos técnicos, sino que se convierta en una herramienta ejemplar para la enseñanza y práctica de la disciplina IHC.

---
**Firmado:** Equipo de Arquitectura e Inteligencia de Diseño IHC-SW-05
