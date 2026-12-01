# Clase 4 — Una cabeza de atención de Transformer en NumPy (y GPT-2 en local)

> Taller de Herramientas de IA · 01/10/2026
> Clase práctica guiada por tests. La teoría matemática profunda corresponde a la asignatura de Deep Learning; aquí se busca entender **qué entra, qué hace el código y qué sale**.

## Dinámica de la sesión

- Mini-repo con un ejercicio guiado por **tests** (`pytest`): embeddings, softmax, cabeza de atención y máscara causal. Al principio fallan todos; el objetivo es hacerlos pasar con ayuda del agente.
- Pasos iniciales en cualquier repo: tener Python instalado y ejecutar `pip install -r requirements.txt`.
- El repo incluye un **visualizador** para ver en tiempo real matrices y pesos de atención, y enlaces a recursos.
- Truco: si quieres que el agente no "haga trampa", mueve los tests fuera del repo. Aun así, el Transformer está tan presente en Internet que hasta un modelo pequeño lo resuelve casi a la primera.
- Idea de fondo: **"cacharrear"**: romper el código, cambiar cosas, preguntar al agente "¿qué me falta para pasar de una cabeza a un Transformer completo?". Reto ideal: ampliar el vocabulario a unos cientos de palabras y entrenarlo con un dataset abierto.

## Simplificaciones del ejercicio

- Vocabulario de **17 palabras** completas (en la realidad son *tokens*, fragmentos de palabra; GPT-3 maneja decenas de miles).
- Embeddings de **4 dimensiones** (en la realidad, miles).
- **Pesos fijos inventados** (en la realidad se aprenden entrenando con forward/backward hasta minimizar el error).
- Una sola cabeza de atención (un modelo real apila muchas cabezas y bloques).

## Los cuatro conceptos que construyen la atención

### 1. Tokenización + embeddings
- Normalizar el texto (minúsculas), mapear cada palabra a su **ID** del vocabulario (o "desconocida" si no está).
- **Embedding**: vector de números asociado a cada token que "apunta" a una dirección en un espacio semántico de muchas dimensiones. Palabras con significado parecido quedan cerca y se pueden sumar/restar direcciones (`rey − hombre + mujer ≈ reina`).
- La frase "pedir un crédito al banco" (5 palabras) × embeddings de 4D → **matriz 5×4** (se obtiene seleccionando/multiplicando con la matriz del vocabulario 17×4).
- El embedding inicial es **estático**: "rey" solo significa "rey". Al pasar por el Transformer se va enriqueciendo con el contexto de la frase (un rey nórdico, que vive en Escocia…).

### 2. Softmax
- Convierte un vector de números (grandes, pequeños, negativos) en **probabilidades entre 0 y 1 que suman 1**. Una línea de código.
- Aparece por todas partes en el Transformer. En generación se usa al final para elegir el siguiente token (el de mayor probabilidad, o muestreando según la temperatura) y deshacer el embedding para recuperar la palabra.

### 3. Atención: Query, Key, Value
- Cada palabra genera tres vectores multiplicando su embedding por tres matrices de pesos:
  - **Query (Q)**: qué pregunta esa palabra.
  - **Key (K)**: qué responden las demás.
  - **Value (V)**: la información que aporta cada una.
- Fórmula:

  ```
  Attention(Q, K, V) = softmax( Q · Kᵀ / √d_k ) · V
  ```

- Resultado: para cada palabra, una **media ponderada** de las demás según su relevancia → los pesos de atención.
- Truco histórico de depuración: imprimir las **formas (shapes)** de las matrices en cada paso para comprobar que las multiplicaciones son correctas. Hoy el agente puede hacerlo y visualizarlo por ti.

### 4. Máscara causal
- Cada palabra solo puede atender a las **anteriores**, no a las futuras (al generar texto no conoces lo que viene después).
- Ejemplo: en "el banco del parque", al procesar "banco" todavía no se ve "parque".

> **Resumen**: vectores (embeddings) + preguntas y respuestas entre palabras (Q/K/V) + softmax + máscara = **atención** ("Attention is all you need"). La atención es una media ponderada entre palabras que no mira al futuro.

## Más allá de una cabeza

- Un Transformer apila muchas cabezas y bloques; cada uno aprende **combinaciones distintas de conceptos**.
- Tras la atención va un **MLP (perceptrón multicapa)**, con pesos completamente distintos de los de atención. En pre-training se entrena toda la red de una pasada; en mid/post-training o fine-tuning se puede congelar o eliminar partes.
- **Interpretabilidad mecanicista (mech interp)**: rama que "interroga" a las neuronas tras el entrenamiento (con *probes*) para saber qué conceptos activan. Aún no se entienden todas las conexiones de los modelos punteros.
- **Destilación / cuantización**: comprimir un modelo grande en uno pequeño usando datos generados por el grande; siempre se pierde algo de inteligencia.
- **Multimodalidad**: tokenizadores especiales que convierten imágenes y vídeo en *parches*. Gemini es el referente en vídeo (relaciones entre frames). Las mejoras de arquitectura recientes son sobre todo de eficiencia (memoria, GPUs, kernels optimizados como DeepSeek).
- **Embeddings en RAG**: un modelo de embeddings convierte texto en vectores sin pasar por todo el Transformer. Captura el significado general pero no las relaciones finas entre palabras; es mucho más eficiente → ideal para filtrar, buscar y categorizar documentos (se verá en la clase 5).

## Demo: GPT-2 en local con nuestra atención

- Con los pesos descargados de GPT-2 (pequeño) y un *runner* en NumPy, se sustituye su atención por el `attention.py` del ejercicio y genera texto coherente ("Alan Turing theorized that computers would one day become the most powerful machines on the planet…").
- Evolución: GPT-1 frases legibles → GPT-2 párrafos cortos coherentes → GPT-3 textos largos.
- Propuesta: modificar la atención y ver cómo se "rompe" la escritura de GPT-2.

## Datos confidenciales: cómo usar IA cuando no puedes compartir datos

- Usar el modelo solo para **generar el código** a partir de **datos sintéticos** con la misma forma/estructura que los reales; ejecutar después el código en local con los datos reales y describir solo los resultados.
- Explicar al modelo los matices y ambigüedades de los datos sin enviarlos.
- Modelo **local/open source** para resumir los datos y pasar solo el resumen al modelo potente.
- Ofertas corporativas con **retención cero de datos** o modelos soberanos/europeos.
- Precaución: no poner en producción código generado por modelos pequeños locales sin revisarlo.

## Aprender con IA

- Pedir explicaciones de cualquier concepto adaptadas a tu nivel; pegar capturas de pantalla de lo que no entiendas (los modelos entienden bien imágenes).
- Hoy se pueden generar vídeos explicativos completos con una *skill* reproducible (guion → animación → voz → subtítulos).

## Ideas de proyecto quant surgidas en clase (útiles para el hackathon)

- **Datos alternativos** (posts de redes sociales, noticias) para modelar riesgo/coberturas de cartera ante eventos (elecciones, reuniones políticas, discursos de la Fed).
- **API de Polymarket** como input: probabilidades agregadas de humanos sobre eventos (ojo: la resolución de mercados puede revertirse).
- **Indicador de amplitud de mercado (market breadth)** combinando datos públicos de la Fed, liquidez, primas de opciones… → score → estrategia simple (p. ej. con media móvil de 50) → backtest.
- **Revisión cruzada**: que un modelo de otro proveedor revise si el modelo inicial tiene errores metodológicos.
- Fuentes de datos: Yahoo Finance, APIs de mercado. El cuello de botella suele ser el coste y almacenamiento de datos.

## Recursos

- Serie de 3Blue1Brown sobre Transformers y redes neuronales.
- Vídeos de Andrej Karpathy (nanoGPT, construir GPT desde cero).
- Páginas interactivas de explicación de la atención (enlazadas en el visualizador y el foro).
- Podcast de Dwarkesh Patel (patrocinado por Jane Street).

## Próxima clase

Técnicas para construir aplicaciones sobre LLMs: **RAG**, embeddings y otros patrones. "Ahora que tengo un procesador de texto, ¿qué construyo con él?"
