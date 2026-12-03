---
status: current
type: guide
area: core
audience: both
answers: "el modelo de aprendizaje concept-first del template"
canonical: true
updated: 2026-12-03
---

# Núcleo — aprendizaje concept-first

> **Qué responde:** qué es el template, cómo se aprende con él y qué es invariante
> en cualquier dominio.
> **Qué no cubre:** el detalle de cada pack, el schema de currículo
> ([`curriculum-schema.md`](curriculum-schema.md)) ni el contrato de sesión
> ([`session.md`](session.md)).
> **Estado:** v0.2 draft; se valida con el piloto `learning-robotics`.

## 1. Principio

El template no enseña un dominio. Hace que el aprendizaje sea **explícito,
practicado y evidenciado**.

```text
Concept-first · practice-driven · evidence-gated
```

- **Concept-first:** primero el objetivo, el vocabulario y el modelo mental.
- **Practice-driven:** el aprendizaje se demuestra haciendo, no leyendo.
- **Evidence-gated:** no se avanza sin evidencia de recall, explicación y aplicación.

**Code-first no es el núcleo.** Es el medio de práctica del pack de programación.
En fotografía el medio es una cámara; en emprendimiento, una entrevista; en
comunicación, una grabación.

## 2. El bucle

```mermaid
flowchart LR
  G["Objetivo"] --> D["Diagnóstico"]
  D --> M["Mapa de skills 0–5"]
  M --> C["Concepto y términos"]
  C --> E["Ejemplo resuelto"]
  E --> P["Predicción"]
  P --> A["Práctica"]
  A --> V["Evidencia"]
  V --> R["Repaso espaciado"]
  R --> J["Proyecto / transferencia"]
  J --> G
```

**Figura 1 — Bucle de aprendizaje.** El proyecto no es el premio final: es donde
se prueba la transferencia.

## 3. Tres tipos de conocimiento

| Tipo | Qué es | Cómo se comprueba | Artefacto |
| :--- | :--- | :--- | :--- |
| **Hecho** | Dato que se recuerda | Recall sin ayudas | Flashcard, respuesta corta |
| **Concepto** | Modelo con relaciones | Explain-back en tus palabras | Nota, grabación, explicación |
| **Habilidad** | Tarea que se ejecuta | Aplicación a una variante nueva | Código, foto, pitch, grabación |

Un concepto puede estar explicado y no aplicado; una habilidad puede estar
aplicada y no retenida. El estado no es un checkbox.

## 4. El 20/80

El **20 %** es el conjunto de conceptos y vocabulario que soportan la mayor parte
de la práctica. No es un porcentaje fijo: se calcula por dominio.

| Dominio | 20 % conceptual | 80 % práctica |
| :--- | :--- | :--- |
| Robótica | marcos, rotaciones, transformadas, FK, espacios | 3-DOF, IK, Jacobiano, ROS2, simulación |
| Fotografía | exposición, luz, composición | 100 fotos, edición, crítica |
| Emprender | cliente, problema, propuesta de valor, MVP, unit economics | entrevistas, landing, pitch, ventas |
| Comunicación | estructura, audiencia, mensaje, delivery | grabar, feedback, repetir |

El 20 % se **enseña**. No se espera que el alumno lo descubra desde una kata.

## 5. Evidencia

| Estado | Significado |
| :--- | :--- |
| `new` | Sin evidencia |
| `learning` | Intentado con ayuda |
| `explained` | Explain-back pasado en una visita posterior, sin notas |
| `applied` | Tarea nueva pasada sin pistas |
| `retained` | Revisión diferida (≥7 días) pasada sin pistas |

La evidencia se registra con fecha, tipo, resultado, pistas y confianza previa.
La confianza no decide el estado; la evidencia sí.

## 6. Contrato de sesión

Toda sesión sigue [`session.md`](session.md):

1. Objetivo.
2. Diagnóstico.
3. Mapa de skills.
4. Concepto y términos.
5. Ejemplo resuelto análogo.
6. Predicción.
7. Práctica.
8. Explain-back y evidencia.
9. Repaso espaciado.

## 7. Packs

El core es domain-agnostic. Cada pack define:

- el medio de práctica;
- el artefacto que se produce;
- cómo se verifica;
- el proyecto integrador;
- ejemplos y rúbricas.

Ver [`../packs/README.md`](../packs/README.md).

## 8. Reglas no negociables

1. **Ningún término nuevo sin definición.** Si aparece una palabra que el alumno
   no puede explicar, se define antes de seguir.
2. **Diagnóstico antes de enseñar.** No se asume el nivel.
3. **Una pregunta a la vez.** Se espera la respuesta.
4. **Ejemplo resuelto análogo, no la solución del ejercicio.**
5. **El alumno escribe el artefacto.** El agente no escribe `work/` ni los docs
   del proyecto.
6. **Sin evidencia no hay avance.**
7. **El agente no adula.** “No exactamente, ¿por qué pasaría X?” es mejor que
   “¡buen intento!”.
8. **El proyecto es del alumno.** El agente pregunta, revisa y señala huecos.

## 9. Qué no es

- No es un curso lineal.
- No es un chat que explica y ya.
- No es una máquina de generar código.
- No es un Pomodoro ni un tracker de horas.
- No es un knowledge graph automático.
- No es una app: es un repo, un contrato y una evidencia.
