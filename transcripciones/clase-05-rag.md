# Clase 5 — RAG: embeddings, chunking, ranking y recuperación con citas

> Taller de Herramientas de IA · 14/10/2026
> Formato invertido, **ensayo del hackathon**: ~45–60 min construyendo un RAG con el agente sobre un repo de acompañamiento, y después demos de 5 minutos de los alumnos.

## Objetivo

Saber **construir un RAG** (*Retrieval-Augmented Generation*, paper de 2020).

- Los modelos base son muy buenos, pero no conocen datos privados ni posteriores a su entrenamiento.
- RAG = darle al modelo **acceso a buenos documentos** en el momento de la consulta, con **trazabilidad**: cada respuesta debe poder citar de qué fragmento viene.
- No se entrena ningún modelo: solo se le dan documentos y herramientas para usarlos de forma fiable.
- Repo de la clase: tests de los componentes básicos + mini-demo con documentos de un **banco central** y datos financieros básicos. Incluye opción **100 % local** (modelo open source de OpenAI *gpt-oss* + embeddings locales) para no depender de APIs.

## Componentes de un RAG

1. **Ingesta y extracción** de documentos (PDF, texto…).
2. **Chunking**: trocear documentos en fragmentos (p. ej. ~800 caracteres). Fragmentos más pequeños o menos fragmentos recuperados → menos tokens pero se pierde contexto; más fragmentos → más precisión y más coste.
3. **Embeddings**: convertir cada fragmento (y la pregunta) en vectores. Modelos especializados (Cohere, Google…) dan mucha calidad.
4. **Retrieval**: buscar los fragmentos más cercanos a la pregunta (top-k). Puede ser **búsqueda híbrida** (palabras clave/estructurada + semántica).
5. **Re-ranking**: un modelo reordena los candidatos por relevancia real.
6. **Generación**: el LLM responde usando solo los fragmentos recuperados, **citando las fuentes**.

### Base de datos vectorial
- En la demo se usa NumPy; en producción, una **vector DB**: una base de datos que además guarda vectores.
- Hoy casi todas las bases de datos tienen extensión vectorial (Postgres/pgvector, Cosmos DB, opciones en Google y AWS). Elegir la del ecosistema que ya uses y que menos trabajo de integración dé.

## ¿RAG o búsqueda agéntica?

- **En repos de código el RAG ha perdido peso**: los agentes están entrenados para la **búsqueda progresiva** (*progressive disclosure*: leer estructura, grep, abrir el archivo concreto). Cursor eliminó en 2026 su índice semántico de código (aunque había entrenado su propio modelo de embeddings) y usa búsqueda rápida tipo grep.
- **En documentos poco estructurados** (PDFs, formatos difíciles de extraer) el RAG **sigue siendo muy útil**.
- Una **bóveda tipo Obsidian con un archivo índice** permite al agente navegar notas sin RAG (abre el índice y va directo al archivo).
- Para **exponer el conocimiento a terceros** (producto, empresa, usuarios) no vas a darles tu Claude Code: ahí se construye un RAG (embeddings puros o búsqueda híbrida).
- Bases enormes (cientos de GB, p. ej. vulnerabilidades con snippets) → RAG.

### Demo de un alumno: RAG vs agente sobre una bóveda de notas
- Benchmark sobre apuntes del máster (derivados, duración de Macaulay, microeconomía…): **Claude Code en modo headless** con progressive disclosure vs **RAG**.
- Resultado: ambos precisos, pero el agente tarda ~3× más y gasta muchos más tokens. El RAG gana en velocidad y coste; siguiente paso: ajustar embedding/reranker para igualar la precisión.

## Agentic RAG

- Se puede usar el RAG "en crudo" o **darlo como herramienta a un agente**, exponiendo sus **hiperparámetros de búsqueda** (número de fragmentos, filtros, reformular o descomponer la pregunta).
- El agente puede iterar y hacer búsquedas progresivas → respuestas más ricas (p. ej. una pregunta difícil como "inflación de la zona euro en agosto de 2026" resuelta descomponiendo la consulta).
- Contrapartida: **más latencia, más coste y riesgo de bucles infinitos**. Cuanto más control cedes, más riesgos.
- Fallo típico observado: el sistema decía que algo "no estaba en los documentos" cuando sí estaba, porque se rendía tras los primeros fragmentos → dejar que el agente amplíe la búsqueda.

## Cómo evaluar un RAG

- Crear un **evaluation set**: preguntas con su **respuesta de oro (gold standard)**. Al principio puedes inventarlas; con el uso real verás las consultas típicas y lo irás refinando.
- **Congelar el set** y cambiar **un solo componente cada vez** (chunking, embeddings, reranker, modelo generativo) para medir qué aporta cada uno.
- Medir también **tokens, coste y latencia** por pregunta: en producción todo es un trade-off entre velocidad, coste y precisión.

## Buenas prácticas de desarrollo vistas en las demos

- **Fallback de modelo**: si la API falla (límite de rate, caída del proveedor), tener siempre un modelo de repuesto (otro proveedor, Azure, modelo local). Lección aprendida en directo.
- **Plan mode / spec primero**: antes de implementar, generar una **especificación** y un **plan** en lenguaje natural y **revisarlos línea a línea**. Lo que queda en el plan "va a misa".
  - Skills de la comunidad como **Superpowers** (spec → plan → implementación, con agentes en paralelo que contrastan el plan con el spec, que es la *single source of truth*).
  - Alternativa sin plan mode: terminar el prompt con "no asumas nada; explícame qué crees que quiero y pregúntame todas las dudas para clarificar el objetivo".
- **Context poisoning**: si en el spec, el plan o el AGENTS.md queda algo erróneo, el agente lo seguirá aunque le pidas lo contrario. Revisar bien lo que se le da; a veces hay que empezar de cero.
- **Frontend**: la skill **Frontend Design** mejora mucho la estética de las interfaces. Usar guías de estilo coherentes.
- **Tests end-to-end de la UI** con Playwright (comprobar que nada se rompe tras cada cambio).
- Usar la suscripción como API (token de la suscripción + SDK) para benchmarks; es zona gris.
- **Nunca subir credenciales** al repo: usar `.env` y publicar un `.env.example`.
- **Dictado por voz** para interactuar con los agentes.
- Librerías de skills compartidas: hoy se combinan librerías de código con **librerías de instrucciones en texto** (buenas prácticas compartibles).

## Cómo presentar una demo (clave para el hackathon)

Hay que saber defender:
- Con **qué tecnología** está construido y en qué se basa.
- El **flujo de usuario** y **qué valor aporta** el producto.
- Sus **límites** y dónde se queda corto.
- El **roadmap**: cómo lo mejorarías.

> No vale "se lo pedí al agente y no sé lo que ha hecho". Hay que **dominar lo que se ha construido**. Y acostumbrarse a que las demos fallen en directo.

## Otros ejemplos de la clase

- **Terminal tipo Bloomberg** construida por el profesor en ~30 min (Opus en Cursor): datos abiertos sin API key de Yahoo Finance y Deribit (BTC/ETH), búsqueda por ticker, gráficos, volatilidad, cadenas de opciones, heatmaps, skew… Flujo: mejorar el prompt del alumno con el modelo → primera iteración (~18 min) → pasarle el prompt original y preguntarle "¿qué te falta?" → completar. Publicada en el GitHub del profesor para clonarla.
- RAG con interfaz React + Vite que muestra los fragmentos de origen.
- Con modelos gratuitos (OpenCode, Composer) también se puede prototipar, aunque los mejores modelos aceleran mucho.

## Novedades mencionadas

- Nuevos modelos de **embeddings** y **re-ranking** (Google, Cohere). Cohere es históricamente referente en embeddings y rerankers.
- El profesor recopiló en el foro benchmarks de chunking, embeddings, reranking y RAG en general.

## Idea final

> Cuanto más output inteligente saques de los mismos modelos y tokens, más valioso serás para tus proyectos, tu equipo o tu empleador.
