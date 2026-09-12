# Status — Cockpit Operativo

> **Estado operativo SOLO.** Conceptos → Obsidian · Historia → [`session-log.md`](session-log.md). Iniciar cada sesión con: `status.md` + `git log -1`.

## Configuración del Stack Activo
- **Lenguaje Principal:** C (o Go / Python / Rust según el roadmap del repo).
- **Herramienta de Ejecución:** `just run <archivo>` (compila con ASan/UBSan en C, `-race` en Go, etc.).
- **Comprobación Rápida:** `just test <archivo>`.

---

## Cómo operar este archivo
- "¿Qué toca hoy?" → Se responde con la fila de hoy de *Current Week* + el **Contrato de la Kata Diaria** de abajo.
- Al cierre de sesión: `[ ]` → `[x]` en la fila del día + entrada al `session-log.md` + resumen en Historial.
- Al cerrar la semana (Dom): archivar las filas en `session-log.md`, abrir la siguiente semana y dejar resumen de 2 líneas.
- **Code-First:** Cada día empieza con el reto en código. El recurso just-in-time se consulta SOLO si el código falla o falta la firma.
- **Inverted PBL:** De lunes a viernes se dominan conceptos diarios para desbloquear el hito del sábado en `projects/<nombre-proyecto>/`.
- **Estructura Atómica de Ejercicios:** Los ejercicios de refuerzo y stretch goals viven **dentro** de la subcarpeta `exercises/` del concepto correspondiente (ej. `1-basics/01-starter-concept/exercises/`), NUNCA sueltos en la raíz.

---

## Contrato diario de respuesta (obligatorio para la IA)

Al pedir "¿qué toca hoy?", el agente DEBE evaluar si corresponde a una **Kata de Concepto (Lunes a Viernes)** o a un **Milestone de Proyecto (Sábado / Días de Hito)**:

### 🟢 Modo A: Kata Diaria de Concepto (Lunes a Viernes)
1. **Árbol de contexto + Milestone Bridge:**
   - Cadena jerárquica (ej. `Área → Nivel → Módulo → Concepto`).
   - **Impacto en el Proyecto del Sábado:** 1 oración precisa explicando por qué dominar este concepto hoy es indispensable para la versión o feature del fin de semana en `projects/`.
2. **La Kata del Día (Reto Principal):** Objetivo preciso en 1 oración + archivo a crear/editar con ruta exacta (ej. `1-basics/01-starter-concept/1-concept-demo.c`) + comando `just run <archivo>`.
3. **Especificación Técnica (Contrato de Aceptación):** Syscalls/APIs clave requeridas + flujo de ejecución esperado + salida esperada en terminal y código de retorno (`echo $?`) + comando de prueba en 1 línea (`just test <archivo>`).
4. **Recurso Just-in-Time (JIT):** Nombre + link, se abre **SOLO** si el código falla o falta la firma.
5. **Plantilla de comentarios estructurada:** Cabecera con `@title`, `@phase`, `@learn`, `@open_questions` y `@connect_with`.
6. *(Opcional)* **Stretch Goal / Ejercicios:** Rutas de ejercicios en la subcarpeta `exercises/` del concepto.

### 🟡 Modo B: Milestone de Integración de Proyecto (Sábado / Días de Hito)
**Invariante de Cero Cucharas en Diseño:** Prohibido dar la solución técnica o escribir documentación/código de proyecto.
1. **El Hito Objetivo:** Versión a alcanzar (ej. `v1.0`, `v1.5`) y ruta en `projects/<proyecto>/`.
2. **Transferencia Semanal:** Conceptos de Lun–Vie a integrar y pregunta de impacto en la arquitectura.
3. **Fase 1 (Diseño por el Alumno):** Indicar al alumno que redacte en `projects/<p>/docs/pseudocode-vX.Y.md` su propio análisis (`Problema → Opciones y Trade-offs → Decisión → Pseudocódigo Propio → Checklist`).
4. **Pausa para Peer Review Socrático:** La IA desafía el diseño presentado con preguntas críticas de edge cases antes de la fase de código.
5. **Fase 2 (Implementación y Tag):** El alumno codifica en `src/`, verifica con herramientas runtime y etiqueta la versión (`git tag -a vX.Y`).

> **Reglas de Interacción:** Single-Focus (1 sola pregunta a la vez). Si el desarrollador modifica código o ejecuta comandos, el código **ES** la respuesta (anular preguntas previas sin acumular deuda). Diagramas en el chat en **cajas ASCII nativas**; el Zettel de Obsidian lo genera la IA al cierre con sintaxis Mermaid.

---

## Estado actual — Semana 1

> Enfoque de la semana: [Definir objetivo de la semana]

| Día | Tema | Archivo (intento code-first) | Recurso JIT | Zettel al cierre (IA) | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Lun 1 | **[Tema Día 1]** | `1-basics/01-starter-concept/1-concept-demo.c` | [Link / Man page] | `[Tema] - [Ámbito].md` | [ ] |
| Mar 2 | **[Tema Día 2]** | `1-basics/01-starter-concept/2-edge-cases.c` | [Link / Man page] | `[Tema] - [Ámbito].md` | [ ] |
| Mié 3 | **[Tema Día 3]** | `1-basics/02-next-concept/1-concept-demo.c` | [Link / Man page] | `[Tema] - [Ámbito].md` | [ ] |
| Jue 4 | **[Tema Día 4]** | `1-basics/02-next-concept/2-edge-cases.c` | [Link / Man page] | `[Tema] - [Ámbito].md` | [ ] |
| Vie 5 | **[Refuerzo / Gotchas]** | `1-basics/02-next-concept/3-reinforcement.c` | [Link / Man page] | `[Tema] - [Ámbito].md` | [ ] |
| Sáb 6 | **[Milestone / Proyecto]** | `projects/starter-project/src/main.c` | [Link / Man page] | `[Tema] - [Ámbito].md` | [ ] |
| Dom 7 | Cierre semanal + Tick | — | — | Revisión Zettels + abrir S2 | [ ] |

- **Blockers:** Ninguno.
- **Ejercicios de refuerzo:** Ubicados en `1-basics/01-starter-concept/exercises/`.

---

## Próxima sesión — TODO
- **Día 1 — Starter Concept:** Implementar primer intento code-first en `1-basics/01-starter-concept/1-concept-demo.c`.

---

## Historial
- (Sin sesiones previas — repositorio recién inicializado).
