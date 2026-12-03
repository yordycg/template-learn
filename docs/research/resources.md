---
status: current
type: reference
area: research
audience: both
answers: "catálogo clasificado de recursos del template"
canonical: true
updated: 2026-12-03
---

# Catálogo de recursos

> **Qué responde:** qué recurso es evidencia, método, AI tutor, dominio o
> herramienta, y dónde se guarda.
> **Qué no cubre:** el análisis profundo de cada fuente.

## 1. Recursos nuevos (X)

| ID | Recurso | Qué aporta | Categoría | Evidencia | Destino |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `RES-AI-001` | [Jane Street — socratic-tutor](https://github.com/janestreet/agent_skills) | Diagnóstico, mapa 0–5, una pregunta, repaso espaciado, examen final | AI tutor / método socrático | Práctica real | `ai-tutors.md` |
| `RES-M-001` | [HSVSphere — Socratic Tutor](https://x.com/HSVSphere/status/2128247619331719380) | Experiencia con el skill; “el último 20 % es lo difícil” | AI tutor / testimonio | Opinión | `ai-tutors.md` |
| `RES-M-002` | [TheHumanCode — Learn Any Skill in 20 Hours](https://x.com/TheHumanCode_6/status/2127765661573394653) | Adquisición rápida: deconstruir, practicar, autocorregir | Método | Secundaria; verificar Kaufman | `methods.md` |
| `RES-META-001` | [Incentivising — which skills are worth learning?](https://x.com/incentivising/status/2126799069574050041) | Matriz para elegir skills | Skill selection | Opinión; imagen no legible | `skill-selection.md` |
| `RES-M-003` | [charu — information into a skill that sticks](https://x.com/charureadss/status/2127002524314161579) | Convertir información en skill | Método | Secundaria; imágenes no legibles | `methods.md` |
| `RES-M-004` | [santi — 80/20 + first principles](https://x.com/santtiagom_/status/2124165793432604844) | Pedir el 20 % de conceptos y explicar desde fundamentos; active recall | Método / AI-assisted | Opinión | `methods.md` |

**Nota:** los threads de X son señales, no evidencia primaria. Los que tienen
imágenes necesitan capturas para una clasificación fina.

## 2. Ciencia del aprendizaje — evidencia primaria

| ID | Recurso | Qué aporta |
| :--- | :--- | :--- |
| `RES-LS-001` | [Dunlosky et al. 2013](https://doi.org/10.1177/1529100612453266) | Practice testing y distributed practice son las de mayor utilidad |
| `RES-LS-002` | [Meta-análisis 2021](https://www.frontiersin.org/journals/education/articles/10.3389/feduc.2021.581216/full) | 242 estudios; efectos de las diez técnicas |
| `RES-LS-003` | [Meta-análisis de aula 2026](https://link.springer.com/article/10.1007/s10648-026-10225-5) | Retrieval ≈0.37, spacing ≈0.20, interleaving ≈0.40 |
| `RES-LS-004` | [Roediger & Karpicke 2006](https://doi.org/10.1111/j.1467-9280.2006.01693.x) | Testing effect; el test supera al re-study a los 2 días |
| `RES-LS-005` | [Cepeda et al. 2006](https://doi.org/10.1037/0033-2909.132.3.354) | Spacing effect |
| `RES-LS-006` | [Hattie & Timperley 2007](https://doi.org/10.3102/003465430298487) | Feedback específico y orientado al proceso |
| `RES-LS-007` | [4C/ID](https://www.4cid.org/wp-content/uploads/2021/04/vanmerrienboer-4cid-overview-of-main-design-principles-2021.pdf) | Whole tasks, variabilidad, fading |
| `RES-LS-008` | [Kestin et al. 2025](https://doi.org/10.1038/s41598-025-97652-6) | Tutor AI estructurado > clase activa; test inmediato |
| `RES-LS-009` | [Bastani et al. 2025](https://doi.org/10.1073/pnas.2422633122) | Ayuda AI sin guardrails perjudica el examen |
| `RES-LS-010` | Bloom 1984 + crítica del 2 sigma | Mastery learning; no prometer 2σ |
| `RES-LS-011` | Bjork — desirable difficulties | El esfuerzo que parece “peor” suele retener más |
| `RES-LS-012` | Chi — self-explanation | Explicar mejora la comprensión |
| `RES-LS-013` | Kapur — productive failure | Fallar antes de la instrucción puede preparar mejor |

## 3. Métodos y frameworks

| ID | Recurso | Qué aporta |
| :--- | :--- | :--- |
| `RES-M-005` | Socratic method | Enseñar preguntando, no dictando |
| `RES-M-006` | [PRIMM](https://computingeducationresearch.org/projects/primm) | Predict → Run → Investigate → Modify → Make |
| `RES-M-007` | [Use-Modify-Create](https://dl.acm.org/doi/10.1145/1929887.1929902) | Use → Modify → Create |
| `RES-M-008` | [Worked examples](https://dl.acm.org/doi/full/10.1145/3560266) | Ejemplos resueltos y fading |
| `RES-M-009` | [Subgoal labels](https://link.springer.com/article/10.1186/s40594-020-00222-7) | Etiquetas de subobjetivo en ejemplos |
| `RES-M-010` | [Parsons problems](https://juholeinonen.com/assets/pdf/ericson2022parsons.pdf) | Práctica temprana con menos carga |
| `RES-M-011` | Mastery learning | Gate por dominio, no por tiempo |
| `RES-M-012` | Deliberate practice | Practicar la debilidad con feedback |
| `RES-M-013` | 80/20 + first principles | Priorizar el núcleo y explicar desde fundamentos |
| `RES-M-014` | 20-hour method | Momentum inicial; no es maestría |
| `RES-M-015` | Feynman technique | Explicar simple para detectar huecos |
| `RES-M-016` | Active recall + spaced repetition | Recuperar y espaciar |
| `RES-M-017` | Interleaving | Mezclar tipos de problema |
| `RES-M-018` | Project-based learning | Transferencia a una tarea completa |
| `RES-M-019` | [Teaching Tech Together](https://teachtogether.tech/en) | Diseño de lecciones de programación |
| `RES-M-020` | [The Programmer's Brain](https://www.manning.com/books/the-programmers-brain) | Lectura de código, chunking, carga cognitiva |
| `RES-M-021` | *Make It Stick* | Evidencia divulgativa de retrieval/spacing |
| `RES-M-022` | *Ultralearning* | Proyecto agresivo y autodirigido |
| `RES-M-023` | *How to Take Smart Notes* | Notas atómicas y Zettelkasten |

## 4. AI tutors y harnesses

| ID | Recurso | Qué aporta |
| :--- | :--- | :--- |
| `RES-AI-002` | [LearnHarness](https://github.com/amosblomqvist/learnharness) | Probe → plan → teach → practice; evidencia; FSRS |
| `RES-AI-003` | [The Learning Harness](https://learningharness.org/method) | Facts/concepts/abilities; verification is king |
| `RES-AI-004` | [LearningMAP](https://github.com/ai-for-edu/LearningMAP) | Tutor adaptativo con knowledge graph |
| `RES-AI-005` | [Primoria](https://github.com/ZhangJunQiu-Alan/Primoria) | Cursos, quizzes, memoria del learner |
| `RES-AI-006` | [Adaptive Learning OS](https://github.com/Apepsis/Adaptative-Learning-OS) | BKT, FSRS, error patterns |
| `RES-AI-007` | [Aether](https://github.com/kristenqin/aether), [LearnGraph](https://github.com/fenago/LearnGraph) | Knowledge graph + recomendación |
| `RES-AI-008` | [Anki + FSRS](https://github.com/open-spaced-repetition/free-spaced-repetition-scheduler) | Scheduler de hechos |

## 5. Skill selection y meta

| ID | Recurso | Qué aporta |
| :--- | :--- | :--- |
| `RES-META-002` | T-shaped skills | Profundidad + amplitud |
| `RES-META-003` | Learning in public | Feedback y portfolio |
| `RES-META-004` | Deliberate practice + portfolio | Evidencia para entrevistas |

## 6. Dominio — robótica

| ID | Recurso | Qué aporta |
| :--- | :--- | :--- |
| `SRC-ROB-001` | Taller Humanoides (curso) | Secuencia y contexto |
| `SRC-ROB-002` | [Modern Robotics](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) | Libro/curso de referencia |
| `SRC-ROB-003` | Siciliano — *Robotics: Modelling, Planning and Control* | Cinemática y control |
| `SRC-ROB-004` | Craig — *Introduction to Robotics* | Transformaciones y cinemática |
| `SRC-ROB-005` | [Robotics Toolbox for Python](https://github.com/petercorke/robotics-toolbox-python) | Herramientas |
| `SRC-ROB-006` | Kajita — *Introduction to Humanoid Robotics* | Track futuro |
| `SRC-ROB-007` | [Underactuated Robotics](https://underactuated.mit.edu/) | Caminar y control |
| `SRC-ROB-008` | [Stanford CS223A](https://cs.stanford.edu/groups/manips/teaching/cs223a/) | Curso de introducción |

## 7. Estándares y herramientas

| ID | Recurso | Qué aporta |
| :--- | :--- | :--- |
| `RES-STD-001` | [CS2023](https://csed.acm.org/) | Knowledge areas y competencias |
| `RES-STD-002` | [SWEBOK v4](https://www.computer.org/education/bodies-of-knowledge/software-engineering) | Ingeniería de software |
| `RES-STD-003` | [DAMA-DMBOK](https://www.damadmbok.org/dmbok-framework) | Data management |
| `RES-STD-004` | [1EdTech](https://standards.1edtech.org/) | xAPI/CASE/QTI/LTI |
| `RES-TOOL-001` | [OSSU](https://cs.ossu.dev/), [Teach Yourself CS](https://teachyourselfcs.com/) | Secuencias abiertas |
| `RES-TOOL-002` | [The Odin Project](https://www.theodinproject.com/), [Full Stack Open](https://fullstackopen.com/en/) | Currículos project-based |
