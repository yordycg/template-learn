# Learning Cockpit Template — concept-first

> **Estado:** v0.2 draft. El scaffold se extrae del piloto
> `yordycg/learning-robotics`. Hasta que v0.2 se valide,
> [`yordycg/learning-path`](https://github.com/yordycg/learning-path) sigue siendo
> la fuente activa del pilar Learn.

Plantilla para repositorios de estudio **domain-agnostic**: sirve para
programación, robótica, fotografía, emprendimiento, comunicación o cualquier
dominio que se pueda descomponer en conceptos, práctica y evidencia.

## 🧠 Principio

```text
Concept-first · practice-driven · evidence-gated
```

- **Concept-first:** primero objetivo, vocabulario y modelo mental.
- **Practice-driven:** se aprende haciendo.
- **Evidence-gated:** no se avanza sin recall, explicación y aplicación.

**Code-first no es el núcleo.** Es el medio de práctica del pack de programación.
En fotografía es la cámara; en emprendimiento, una entrevista; en comunicación,
una grabación.

## 🔁 El bucle

```text
Objetivo → Diagnóstico → Mapa de skills → Concepto y términos
→ Ejemplo resuelto → Predicción → Práctica → Evidencia → Repaso → Proyecto
```

El proyecto no es el premio final: es donde se prueba la transferencia.

## 📂 Estructura

```text
├── AGENTS.md                 # contrato del agente
├── docs/
│   ├── core.md               # teoría del template
│   ├── session.md            # contrato de sesión
│   ├── curriculum-schema.md  # schema de curriculum.yaml
│   ├── research/             # evidencia, métodos, AI tutors
│   └── roadmap.md            # roadmap del repo (scaffold)
├── packs/                    # programación, fotografía, emprendimiento, comunicación
├── projects/                 # proyecto integrador (autoría del alumno)
├── 1-basics/, 2-advanced/, 3-expert/  # scaffold legacy de programación
└── Justfile
```

El scaffold `1-basics/2-advanced/3-expert` es del pack de programación; no es un
invariante del core.

## 🚀 Cómo empezar

1. Clona el template o crea un repo desde él.
2. Abre el repo con tu agente (`opencode`, `pi` o `agy`).
3. Pide: **“¿qué toca hoy?”**.
4. El agente sigue [`docs/session.md`](docs/session.md): diagnóstico, concepto,
   ejemplo, predicción, práctica y evidencia.
5. Tú escribes el artefacto; el agente no lo escribe.

## 🧩 Packs

| Pack | Medio de práctica | Artefacto |
| :--- | :--- | :--- |
| Programación | Código + tests | Archivo, test, commit |
| Fotografía | Fotos + edición | Serie de 6–10 fotos |
| Emprendimiento | Entrevistas, landing, pitch | Notas, landing, deck |
| Comunicación | Grabación | Audio/video + rúbrica |

Ver [`packs/README.md`](packs/README.md).

## 📚 Documentos canónicos

- [`docs/core.md`](docs/core.md) — teoría y principios.
- [`docs/session.md`](docs/session.md) — contrato de sesión.
- [`docs/curriculum-schema.md`](docs/curriculum-schema.md) — schema.
- [`packs/README.md`](packs/README.md) — packs.
- [`docs/research/README.md`](docs/research/README.md) — evidencia y recursos.
- [`AGENTS.md`](AGENTS.md) — reglas del agente.

## 🧪 Estado

v0.2 se está extrayendo del piloto `learning-robotics`:

- ledger de evidencia;
- `just due`, `just close`, `just context`;
- schema con `definition/why/terms/examples/misconceptions/practice/evidence`.

Hasta que el piloto cierre, no se usa para proyectos nuevos.
