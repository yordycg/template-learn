---
status: current
type: reference
area: research
audience: both
answers: "dónde vive la investigación del template y cómo se clasifica"
canonical: true
updated: 2026-12-03
---

# Research — evidencia y recursos del template

> **Qué responde:** qué recursos informan el diseño del template y cómo se
> clasifican.
> **Qué no cubre:** los recursos de un dominio concreto; esos viven en el hub o
> en el spoke.

## 1. Regla de ubicación

| Tipo | Dónde vive |
| :--- | :--- |
| Ciencia del aprendizaje, métodos, AI tutors, skill selection | `template-learn/docs/research/` |
| Contenido de dominio (robótica, Go, Postgres, fotografía) | `learning-hub/sources/` o el `SOURCES.md` del hub; mientras tanto, `learning-path/docs/SOURCES.md` |
| Fuentes locales de un spoke | `learning-robotics/docs/sources.md` |
| Decisión de arquitectura | `dotfiles/docs/decisions/` (ADR/plan) que **enlaza** al catálogo |

**No se guardan catálogos de recursos en dotfiles.** Dotfiles es infraestructura
y gobernanza; el catálogo es investigación del template.

## 2. Categorías

| Categoría | Prefijo | Qué contiene |
| :--- | :--- | :--- |
| Ciencia del aprendizaje | `RES-LS-` | Papers, meta-análisis, libros de evidencia |
| Métodos | `RES-M-` | Socratic, PRIMM, 80/20, 20-hour, Feynman, active recall |
| AI tutors | `RES-AI-` | Skills y harnesses de tutoría |
| Skill selection / carrera | `RES-META-` | Qué aprender, T-shaped, portfolio |
| Dominio | `RES-<DOM>-` | Robótica, backend, data, cloud |

## 3. Niveles de evidencia

- `primary`: paper revisado, meta-análisis, libro académico.
- `secondary`: curso, libro divulgativo, artículo técnico, thread con fuentes.
- `opinion`: thread, visual, experiencia personal. Útil como señal, no como
  prueba.

## 4. Triage

> Captura previa: los enlaces y videos de YouTube entran primero por Karakeep (`youtube-karakeep-sync` en `linux-desktop` para la playlist no listada `"Para ver"`). A `inbox.md` llega solo lo ya filtrado hacia investigación del template; ver el mapa completo en `agent-workbench/docs/resources/README.md`.

1. El link entra en `inbox.md` con título, URL y por qué.
2. El agente lo abre y verifica.
3. Asigna ID y lo mueve a la categoría.
4. Si es primario, va a `learning-science.md`.
5. Si es de dominio, va al hub/spoke.
6. Si cambia una decisión, se cita desde el ADR/plan.

## 5. Estado de los 5 recursos nuevos

| Recurso | Estado |
| :--- | :--- |
| Jane Street Socratic Tutor | Verificado; el `SKILL.md` está disponible |
| TheHumanCode — 20 hours | Título legible; falta confirmar si es Kaufman |
| Incentivising — skills | Solo título; la matriz es una imagen no legible |
| charu — information to skill | Solo título; las imágenes no son legibles |
| santi — 80/20 + first principles | Texto legible; buena señal práctica |

Para los dos con imágenes, necesito capturas o el texto para clasificarlos con
precisión.

## 6. Catálogo

Ver [`resources.md`](resources.md).
