# Transcripciones del Taller de Herramientas de IA

Resúmenes de las clases del taller (profesor Juanjo Dolmor) con las ideas y conceptos clave, sin lo superfluo, como material de referencia para el hackathon.

| Clase | Tema | Archivo |
|---|---|---|
| 1 | Qué es un LLM: redes neuronales, tokens, embeddings, atención, entrenamiento vs inferencia, benchmarks | [clase-01-fundamentos-llm.md](clase-01-fundamentos-llm.md) |
| 2 | De LLM a agente: bucle agéntico, harness, herramientas, MCP, skills, hooks, RLVR, elección de herramientas | [clase-02-agentes.md](clase-02-agentes.md) |
| 3 | Primeros pasos con agentes de código: repo + Git, ambigüedad, preguntas de clarificación, AGENTS.md, skills, tests y hooks | [clase-03-primeros-pasos-agentes-codigo.md](clase-03-primeros-pasos-agentes-codigo.md) |
| 4 | Cabeza de atención de un Transformer en NumPy, GPT-2 en local, datos confidenciales | [clase-04-transformer-numpy.md](clase-04-transformer-numpy.md) |
| 5 | RAG: chunking, embeddings, retrieval, re-ranking, agentic RAG, evaluación, cómo presentar una demo | [clase-05-rag.md](clase-05-rag.md) |
| 6 | Workflows con LangGraph: newsletter/informe automático, workflow vs agente, coste y validación | [clase-06-workflows-langgraph.md](clase-06-workflows-langgraph.md) |
| 7 | De prototipo a producto: despliegue (Vercel/VPS), secretos, límites de uso, evaluación, formato del hackathon | [clase-07-de-prototipo-a-producto.md](clase-07-de-prototipo-a-producto.md) |

## Chuleta para el hackathon

1. **Entiende el problema y resuelve ambigüedades** antes de construir: pide al agente preguntas de clarificación o usa *plan mode* / spec, y **revisa el plan línea a línea**.
2. **Repo con Git desde el minuto 1**, `AGENTS.md` con las convenciones del proyecto, commits frecuentes.
3. **Versión base desplegada pronto** (Vercel o similar) y luego iterar en pasos pequeños; sé consciente del tiempo.
4. **Secretos fuera del repo** (`.env` + `.env.example`), API keys solo en backend, **límites de uso** y autenticación si procede.
5. **Combina módulos**: scraping/APIs de datos, workflows (LangGraph), RAG con citas, agentes, LLM con salida estructurada.
6. Lo determinista, en código determinista (cálculos con Python/pandas; scripts reutilizables). El LLM para lo que no es determinista.
7. **Fallback de modelo** por si cae una API.
8. **Set de evaluación** (inputs + respuestas esperadas) y tests reales; verifica números y noticias (los modelos pueden inventar).
9. **Prepara la defensa**: problema, usuario objetivo, valor, tecnología, flujo, límites, problemas encontrados y roadmap. Cada miembro debe poder explicar su parte.

> Nota: la transcripción automática deforma algunos nombres de modelos y herramientas; en los resúmenes se han corregido los evidentes. Las cifras y nombres de modelos caducan rápido: lo importante son los conceptos.
