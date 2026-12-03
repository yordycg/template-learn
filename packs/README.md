---
status: current
type: guide
area: packs
audience: both
answers: "cómo se adapta el core a un dominio sin duplicar el template"
canonical: true
updated: 2026-12-03
---

# Packs — el dominio, no el núcleo

> **Qué responde:** qué es un pack, qué debe definir y cómo se añade.
> **Qué no cubre:** el core ([`../docs/core.md`](../docs/core.md)) ni el schema
> ([`../docs/curriculum-schema.md`](../docs/curriculum-schema.md)).

## 1. Core vs pack

El **core** es invariante:

- objetivo, diagnóstico, mapa de skills;
- términos y concepto;
- ejemplo resuelto;
- predicción;
- práctica;
- evidencia;
- repaso espaciado;
- proyecto.

El **pack** define **cómo se practica** en un dominio.

**Code-first no es el core.** Es el pack de programación.

## 2. Contrato de un pack

Todo pack declara:

| Pieza | Pregunta |
| :--- | :--- |
| `practice` | ¿Qué hace el alumno? |
| `artifact` | ¿Qué produce? |
| `verification` | ¿Cómo se comprueba? |
| `project` | ¿Cuál es el proyecto integrador? |
| `rubric` | ¿Qué es un buen resultado? |
| `examples` | ¿Qué ejemplo resuelto se puede mostrar? |

## 3. Packs iniciales

### Programación

| Pieza | Definición |
| :--- | :--- |
| Práctica | Escribir código y tests |
| Artefacto | Archivo + test + commit |
| Verificación | `just check`, tests, sanitizers, review |
| Proyecto | CLI, API, shell, servicio |
| Rúbrica | Funciona, testeado, idiomático, documentado |
| Ejemplo | Un problema análogo resuelto en el chat |

### Fotografía

| Pieza | Definición |
| :--- | :--- |
| Práctica | Tomar y editar fotos con una intención |
| Artefacto | Serie de 6–10 fotos + edición |
| Verificación | Crítica contra composición, luz y exposición |
| Proyecto | Serie temática |
| Rúbrica | Intención clara, luz controlada, composición, consistencia |
| Ejemplo | Análisis de una foto análoga |

### Emprendimiento

| Pieza | Definición |
| :--- | :--- |
| Práctica | Entrevistas, landing, pitch, ventas |
| Artefacto | Notas de entrevista, landing, deck, métricas |
| Verificación | Feedback de clientes, métricas, revisión de un par |
| Proyecto | Validación de un problema y una solución |
| Rúbrica | Problema real, evidencia de dolor, disposición a pagar |
| Ejemplo | Un caso de discovery resuelto |

### Comunicación

| Pieza | Definición |
| :--- | :--- |
| Práctica | Grabar una explicación, pitch o charla |
| Artefacto | Grabación + transcripción |
| Verificación | Rúbrica de estructura, claridad, ritmo, muletillas |
| Proyecto | Una charla de 5 minutos |
| Rúbrica | Mensaje claro, estructura, audiencia, delivery |
| Ejemplo | Análisis de una charla análoga |

## 4. Cómo se añade un pack

1. Copia la tabla de contrato en `packs/<dominio>.md`.
2. Define el artefacto y la verificación.
3. Añade un ejemplo resuelto análogo.
4. Añade un proyecto integrador y su rúbrica.
5. Crea un `curriculum.yaml` de ejemplo.
6. No dupliques el core: enlaza a `docs/core.md` y `docs/session.md`.

## 5. Qué no es un pack

- No es una plantilla separada.
- No es un currículo completo.
- No es una app.
- No es una excusa para saltarse el concepto y ir directo al artefacto.

El pack cambia el **medio**; el core cambia la **evidencia**.
