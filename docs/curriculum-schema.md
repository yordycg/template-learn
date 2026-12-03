---
status: current
type: reference
area: core
audience: both
answers: "cómo se escribe un concepto en curriculum.yaml"
canonical: true
updated: 2026-12-03
---

# Schema de currículo

> **Qué responde:** los campos de `curriculum.yaml` y cómo se valida.
> **Qué no cubre:** el contrato de sesión ([`session.md`](session.md)) ni los
> packs ([`../packs/README.md`](../packs/README.md)).

## 1. Archivo

```text
curriculum/
└── curriculum.yaml
```

Un archivo por repo o por track. Los IDs son estables y no se reutilizan.

## 2. Ejemplo

```yaml
version: 1
domain: robotics
lane: drill
pack: robotics
goal: "Cinemática directa de un brazo planar 2-DOF"

concepts:
  - id: ROB-D01
    title: "Sistemas de referencia, rotaciones 2D y radianes"
    definition: "Una rotación 2D transforma un punto alrededor del origen."
    why: "La cinemática directa de un brazo 2-DOF es composición de rotaciones."
    terms:
      - "cinemática"
      - "grado de libertad"
      - "rotación"
      - "radianes"
      - "espacio de articulaciones"
      - "espacio de tarea"
    requires: []
    examples:
      - "Rotar (1,0) por 90° da (0,1)."
    misconceptions:
      - "Confundir grados con radianes."
      - "Creer que una rotación cambia la longitud del vector."
    practice:
      - "Implementar rotate(x, y, theta_deg) y probar cuatro casos."
    evidence:
      recall: "Escribir la matriz de rotación desde memoria."
      explain: "Explicar por qué 90° lleva (1,0) a (0,1)."
      apply: "Rotar (0,1) por 90° sin mirar."
      create: "Componer dos rotaciones en una variante nueva."
    sources:
      - ref: SRC-ROB-001
        loc: "Taller Humanoides, M1-S1"
      - ref: SRC-ROB-002
        loc: "Modern Robotics, cap. 2"
    tier: core
    lane: drill
```

## 3. Campos

| Campo | Obligatorio | Qué es |
| :--- | :--- | :--- |
| `id` | Sí | Identificador estable, único |
| `title` | Sí | Nombre corto del concepto |
| `definition` | Sí | Qué es, en una frase |
| `why` | Sí | Por qué importa y con qué conecta |
| `terms` | Sí | Vocabulario que hay que definir |
| `requires` | Sí | IDs de prerrequisitos; puede ser `[]` |
| `examples` | Sí | Ejemplos resueltos análogos |
| `misconceptions` | Recomendado | Errores típicos que hay que desactivar |
| `practice` | Sí | Qué hace el alumno |
| `evidence` | Sí | Checks de recall/explain/apply/create |
| `sources` | Sí | Fuentes con `ref` y `loc` |
| `tier` | Sí | `core`, `support` o `edge` |
| `lane` | Sí | `drill`, `track`, `capstone` o `exam` |

## 4. Reglas

1. **IDs únicos.** Un ID duplicado invalida el currículo.
2. **Prerrequisitos existentes y sin ciclos.**
3. **Todo concepto `core` tiene `definition`, `why`, `terms`, `practice` y
   `evidence.explain`.**
4. **Todo término nuevo aparece en el glosario** del repo o en `terms`.
5. **La relación fuente↔concepto vive aquí**, no en un archivo aparte.
6. **`tier: core` significa “se enseña explícitamente”**, no “se descubre solo”.
7. **`check` es opcional.** Para dominios sin test automático, el explain-back y
   la transferencia son la verificación; se marca `verified: weak`.
8. **Un `create` no se registra el mismo día en que se enseñó el concepto.**

## 5. Ejemplo no-code

```yaml
  - id: PHOT-01
    title: "Triángulo de exposición"
    definition: "La relación entre apertura, tiempo de exposición e ISO."
    why: "Sin controlar la luz, la composición no se puede repetir."
    terms: ["apertura", "obturación", "ISO", "paso", "exposición"]
    requires: []
    examples:
      - "Una escena con poca luz: abrir apertura, subir ISO o alargar obturación."
    misconceptions:
      - "Creer que ISO alto no tiene costo."
    practice:
      - "Tomar 6 fotos de la misma escena cambiando un solo parámetro."
    evidence:
      recall: "Nombrar los tres parámetros y su efecto."
      explain: "Explicar por qué subir ISO compensa menos luz."
      apply: "Resolver una escena nueva sin mirar la guía."
      create: "Serie de 6 fotos con una intención de luz."
    sources:
      - ref: SRC-PHOT-001
        loc: "curso, módulo 2"
    tier: core
    lane: drill
```

## 6. Glosario

Cada repo mantiene `docs/glossary.md`:

| Término | Definición | Concepto |
| :--- | :--- | :--- |
| `cinemática` | Estudio del movimiento sin fuerzas | `ROB-D01` |
| `2-DOF` | Dos grados de libertad | `ROB-D01` |

El agente no puede usar un término nuevo sin añadirlo al glosario.

## 7. Validación

El validador del repo comprueba:

- IDs únicos.
- Prerrequisitos existentes y sin ciclos.
- Campos obligatorios.
- `tier` y `lane` válidos.
- Evidencia con JSON válido.
- `context.md` dentro del tope de líneas.

Si falla, no se avanza.
