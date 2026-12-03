---
status: current
type: guide
area: core
audience: both
answers: "cómo se ejecuta una sesión de aprendizaje en el template"
canonical: true
updated: 2026-12-03
---

# Contrato de sesión

> **Qué responde:** el orden exacto de una sesión y qué hace el agente en cada
> paso.
> **Qué no cubre:** la teoría ([`core.md`](core.md)) ni el schema
> ([`curriculum-schema.md`](curriculum-schema.md)).
> **Scaffold:** el piloto `learning-robotics` ya tiene `just due`, `just close`,
> `just context` y `just backup`; el template los incorpora en v0.2.

## 0. Preparación

El alumno abre el repo y consulta:

```bash
just status
just due
```

- `status`: conceptos, evidencia y siguiente acción.
- `due`: revisiones vencidas.

Si hay vencidas, empiezan por ahí antes de contenido nuevo.

## 1. Objetivo

Una frase: **qué podrá hacer el alumno al final**. No “ver el capítulo 3”.

Ejemplo:

> “Rotar un punto 2D alrededor del origen usando una matriz de rotación.”

## 2. Diagnóstico

El agente hace **3–5 preguntas, una a la vez**, de fácil a difícil, para ubicar
el nivel real. No enseña hasta terminar el diagnóstico.

Si el alumno no sabe un término del objetivo, ese término es el primer hueco.

## 3. Mapa de skills

El agente muestra un mapa ASCII con niveles 0–5:

```text
Tema: rotaciones 2D                         overall: ###....... 30%
-----------------------------------------------------------------
sistemas de referencia     [###.......]  3/5
matriz de rotación         [##........]  2/5  <- foco
radianes                   [####......]  4/5
composición                [#.........]  1/5
```

| Nivel | Significado |
| :--- | :--- |
| 0 | No lo conoce |
| 1 | Lo ha oído |
| 2 | Sigue una explicación |
| 3 | Lo hace con ayuda |
| 4 | Lo hace solo |
| 5 | Lo enseña y maneja casos borde |

## 4. Concepto y términos

Antes de la práctica:

- **Define cada término nuevo** en una frase.
- Da **1–3 ideas** como modelo mental.
- Conecta con lo que el alumno ya sabe.
- Añade el término al glosario si no está.

Ejemplo:

> “Un grado de libertad es una coordenada independiente que describe la
> configuración. Un brazo planar de dos articulaciones tiene 2-DOF: los ángulos
> `θ1` y `θ2`.”

## 5. Ejemplo resuelto análogo

El agente muestra un ejemplo **parecido pero no igual** al ejercicio.

- No escribe el código del ejercicio.
- No redacta el proyecto del alumno.
- Sí puede mostrar matemática, pseudocódigo genérico o un caso resuelto en el
  chat.

Esto es el “worked example” que reduce carga cognitiva en novatos. Se retira
cuando el alumno avanza.

## 6. Predicción

Una sola pregunta antes de practicar:

> “Si rotas `(0,1)` por 90°, ¿qué punto sale?”

La predicción activa el conocimiento previo y hace visible el error antes de
escribir código.

## 7. Práctica

El alumno produce el artefacto del pack:

| Pack | Artefacto |
| :--- | :--- |
| Programación | Código + tests |
| Fotografía | Serie de fotos + edición |
| Emprendimiento | Entrevistas, landing, pitch |
| Comunicación | Grabación + rúbrica |

El agente da:

- el reto en una frase;
- la ruta del artefacto;
- los criterios de aceptación;
- el comando de verificación.

No da la solución.

## 8. Explain-back y evidencia

El alumno explica en sus palabras. El agente evalúa contra los hechos clave y
registra:

```text
tipo: recall | explain | apply | create
resultado: pass | partial | fail
pistas: 0..5
confianza previa: 1..5
artefacto: ruta
próximo repaso: fecha
```

Reglas:

- Un `pass` con pistas no es independiente.
- Un explain-back vago no es `pass`.
- Si el alumno necesitó ayuda, la evidencia lo dice.
- No se registra `transfer` el mismo día en que se enseñó el concepto.

## 9. Cierre

- El alumno escribe 2–3 líneas: qué construyó, qué se rompió, qué sigue.
- El agente actualiza el ledger y el contexto.
- Se programa el repaso: 1d, 3d, 1w, 2w, 1m, 3m.
- `just backup` si aplica.

## Reglas del agente

1. **Una pregunta a la vez.**
2. **No dar la respuesta.** Si el alumno falla, pregunta más fino.
3. **Explicar solo lo que no se puede derivar**, y volver a preguntar.
4. **No adular.** Feedback específico y orientado al proceso.
5. **No escribir el artefacto del alumno.**
6. **No usar un término sin definirlo.**
7. **No avanzar sin evidencia.**
8. **Respetar el tiempo del alumno.** El timeboxing es personal; el template no
   impone Pomodoro ni timers.

## Frases de control

- “Muéstrame el mapa” → renderiza el mapa de skills.
- “Más difícil” / “más fácil” → ajusta dificultad.
- “Solo dime” → responde directo, una vez, y vuelve al modo socrático.
- “Guardar estado” → resume tema, mapa y dudas para retomar.
