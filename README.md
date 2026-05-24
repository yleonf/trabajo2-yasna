# Auditoría del pipeline BookStore con asistente IA

Repositorio de la actividad **"Auditar el pipeline propuesto"** de la Clase 6 del curso **Validación, liberación y pipeline AI-First seguro** (DCC Educación Continua, 2026).

---

## Contexto

El equipo de **BookStore** — una tienda de libros online — incorporó un asistente conversacional basado en `gpt-4o` con recuperación aumentada (RAG) sobre su catálogo en Pinecone. El pipeline de entrega actual va directo desde `git push` a producción en Kubernetes, sin etapas intermedias ni controles que cubran el stack de IA.

La actividad consistió en auditar ese pipeline sobre papel, en grupos de 3, durante 30 min de trabajo + 10 min de exposición. El producto entregable es el análisis escrito que contiene este repositorio.

## Objetivos de la actividad

1. **Identificar los gates faltantes** del pipeline comparado con uno AI-First maduro. Por cada uno: riesgo concreto, etapa exacta donde se inserta, herramienta sugerida.
2. **Listar los riesgos de cadena de suministro** que el pipeline ignora por estar enfocado sólo en el código (modelo, dataset, embeddings, prompts).
3. **Priorizar las mejoras por costo/beneficio**, justificando la primera y la última.

## Contenido del repositorio

| Archivo | Audiencia | Descripción |
|---------|-----------|-------------|
| `Auditoria_Pipeline_BookStore.md` | Técnica | Versión completa con herramientas concretas, comandos, ejemplos de código vulnerable y referencias a casos reales (event-stream, etc.). Pensada para presentación frente a perfiles DevOps / SRE. |
| `Auditoria_Pipeline_BookStore_Simple.md` | General | Misma estructura y conclusiones, pero con la jerga traducida a lenguaje común. Pensada para presentación frente a perfiles no técnicos o como introducción. |
| `README.md` | — | Este archivo. |

Ambos documentos cubren las tres partes solicitadas y comparten la misma tabla resumen final y el mismo orden de priorización.

## Resumen de hallazgos

### Parte 1 · Gates faltantes (13 identificados)

Linter, SAST, secret scanning, dependency scanning, image scanning, SBOM + firma, tag inmutable, tests de integración / E2E, **AI eval gate**, staging, aprobación auditable, despliegue progresivo con rollback, logging centralizado.

### Parte 2 · Riesgos de supply chain IA (7 identificados, 3 destacados)

- Modelo `gpt-4o-latest` sin pinning de versión.
- Dataset RAG de Pinecone sin versionar ni reproducible.
- Embeddings sin estrategia de invalidación coordinada.

### Parte 3 · Top 3 de la priorización

1. **Pinning total** (modelo + imagen base + lockfile) — costo trivial, beneficio máximo.
2. Detector de secretos en commits + push protection.
3. Lockfile + auditoría de dependencias en CI.

Al fondo de la lista queda el despliegue progresivo con Argo Rollouts: muy valioso, pero exige métricas y staging maduros antes de aportar valor real.

## Cómo leer este repositorio

- Si querés la versión rápida para la exposición de 10 min → empezá por la tabla resumen de la Parte 1 y la lista priorizada de la Parte 3.
- Si querés profundizar en una herramienta específica (Trivy, Promptfoo, Cosign, etc.) → la versión técnica tiene ejemplos concretos de cómo se integraría.
- Si vas a explicar el análisis a alguien que no es del área → la versión simple traduce cada término técnico la primera vez que aparece.

## Stack del caso analizado

| Componente | Tecnología |
|---|---|
| Backend | Node.js + Express |
| Base de datos | PostgreSQL |
| Orquestación | Kubernetes (3 réplicas) |
| CI | GitHub Actions |
| Build | Docker (base `node:latest`) |
| LLM | OpenAI `gpt-4o-latest` |
| Vector DB | Pinecone (`catalogo-libros-v1`) |
| Embeddings | `text-embedding-3-small` |

## Información del curso

- **Asignatura:** Validación, liberación y pipeline AI-First seguro (Clase 6)
- **Programa:** DCC Educación Continua
- **Año:** 2026
- **Modalidad:** análisis sobre papel, sin ejecución

## Licencia

Este repositorio contiene material académico producido en el marco del curso. Se distribuye con fines de estudio y referencia.
