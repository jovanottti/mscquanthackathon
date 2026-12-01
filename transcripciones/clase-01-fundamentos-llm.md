# Clase 1 — Qué es un LLM: fundamentos, entrenamiento e inferencia

> Taller de Herramientas de IA · Profesor: Juanjo Dolmor
> Clase introductoria y la más teórica del taller.

## Contexto del taller

- 10 sesiones: 2 de teoría, 7 prácticas (programar con agentes de código, demos de IA y aplicaciones quant) y un **hackathon final** que sirve de evaluación.
- Nota: 1/3 hackathon, 1/3 taller, 1/3 nota media.
- Material (slides HTML interactivas, ejercicios, referencias) en el foro/Canvas.
- Objetivos de la sesión: saber explicar qué es un LLM sin "magia", entender cómo aprende una red neuronal, reconocer token, atención, contexto y sus modos de fallo, y saber filtrar el ruido/hype de redes y noticias sobre IA.

## Por qué el lenguaje era difícil

- Durante décadas los ordenadores manejaban bien números pero no palabras. Se codificaba a mano (p. ej. ontologías médicas con un código por término).
- Modelos clásicos basados en **recuento de palabras y frecuencias** (bag of words): pierden orden, contexto y relaciones. No distinguen "el banco sube los tipos" de "los tipos suben el banco". Servían para buscadores, filtros de spam o análisis de sentimiento básico.
- **Tokenización**: asignar un número a cada palabra o fragmento de palabra. Paso necesario, pero sin una arquitectura capaz de relacionar tokens no daba resultados útiles.
- El punto de inflexión: el paper **Transformer** (Google, 2017). A partir de ahí, más datos + más cómputo = saltos enormes. GPT-4 marcó el paso de "juguete" a herramienta útil; los modelos de razonamiento, el paso a superar al experto medio en muchas tareas.

## Redes neuronales y aprendizaje

- Una red neuronal es un conjunto de capas de neuronas conectadas por **pesos**.
- **Entrenar** = ajustar los pesos para minimizar el error entre valor real y valor predicho.
  - **Descenso de gradiente**: el error es una superficie; en cada iteración se baja hacia el mínimo (puede atascarse en mínimos locales).
  - **Backpropagation**: el error se propaga hacia atrás para reajustar los pesos de cada capa.
- Pregunta clave de la clase: *¿qué cambia en el modelo cuando aprende?* → **los pesos**.

## Idea central: un LLM solo predice el siguiente token

> Un Transformer/LLM **solo predice el siguiente token**, con el mínimo error posible respecto a su distribución de entrenamiento. Todo lo demás (razonar, programar, resumir) emerge de eso.

- Puede reproducir casi cualquier cosa ya presente en los datos e **interpolar** entre ellas (cierta creatividad).
- El lenguaje humano contiene muchísima información codificada; no lo supimos aprovechar hasta tener modelos masivos.

## Piezas de un LLM

### Embeddings
- Representan cada token como un vector; la **distancia geométrica** refleja similitud de uso/significado.
- Permiten aritmética de conceptos: `rey − hombre + mujer ≈ reina` (no siempre exacto; depende del modelo e idioma).

### Atención
- Antes del Transformer los modelos leían secuencialmente y perdían relaciones en textos largos.
- La **atención** calcula la relación de cada token con todos los demás del texto (una matriz de pesos de atención).
- Resuelve la ambigüedad por contexto: "banco" (subió los tipos) ≠ "banco" (el río se inundó).
- Un Transformer **apila bloques de atención**; un LLM apila muchos bloques Transformer (el primer ChatGPT tenía decenas; los actuales, cientos).
- En la sesión 4 se programa un mini-Transformer en NumPy para ver cada bloque.

### Salida: distribución de probabilidad y temperatura
- En cada paso el modelo devuelve una **lista de probabilidades** para el siguiente token (p. ej. "El BCE subió los…" → "tipos").
- **Temperatura**: controla cómo se filtra/muestrea esa distribución.
  - Temperatura 0 → siempre el token más probable. Si pides 100 veces "un número al azar del 1 al 10", obtienes siempre el mismo número.
  - Temperatura alta → más variedad, pero también peor precisión.

> **Consejo práctico**: para clasificar o categorizar, pide al modelo **palabras/etiquetas con una definición asociada**, no números. Los modelos conectan mejor una palabra con su significado que un número.

## Entrenamiento vs inferencia

| | Entrenamiento | Inferencia |
|---|---|---|
| Duración | Meses, una o pocas veces por modelo | Un único pase (*forward pass*) por predicción |
| Hardware | Decenas/cientos de miles de GPUs | Una GPU o un servidor de GPUs |
| Coste | Cientos de miles a cientos de millones de $ | Muy bajo por consulta |
| Pesos | **Cambian** | **Congelados** |

- Fases de entrenamiento: **preentrenamiento** (todo Internet curado) → **instrucción** (tareas escritas por expertos humanos) → **alineamiento** (elegir mejores respuestas según preferencias humanas). También se habla de pre-, mid- y post-training.
- En inferencia importan el **input (prompt)** y el **contexto** (mensajes previos, herramientas…).
- **Memoria de conversación ≠ aprendizaje**: en cada turno se reenvían todos los mensajes anteriores; los pesos no cambian. Ningún producto comercial hace *continual learning* en tiempo real (el feedback se usa en reentrenamientos periódicos).
- **In-context learning** (paper *Many-Shot In-Context Learning*, Google): con muchos ejemplos en el contexto el modelo aprende una tarea nueva (p. ej. traducir un idioma inventado) sin modificar pesos. Más caro, pero útil.
- Hardware: el generalista (NVIDIA) sirve para entrenar e inferir; hay hardware especializado en inferencia (Cerebras, Groq) que no sirve para entrenar.
- Los laboratorios aprendieron qué partes de la red congelar o eliminar por prueba y error ("lobotomizar" capas y medir). La **destilación** convierte un modelo grande en uno pequeño eliminando capas.

## Evolución y tendencias (2026)

- **Escala**: mismos algoritmos base + mejores datos + modelos más grandes → saltos de "niño" (GPT-3) a modelos que superan al experto medio en muchos dominios.
- Lo que ha cambiado recientemente:
  - Contextos de **~1 millón de tokens** (un libro, un repo mediano). Con GPT-3.5 eran ~8.000.
  - Los modelos **razonan antes de responder** y deciden cuánto pensar según la complejidad.
  - Los **modelos abiertos** son ya muy buenos (destilan conocimiento de los grandes), aunque correr uno de frontera en privado exige un servidor de decenas de GPUs (~medio millón de €).
  - **El precio por token se hunde mientras la capacidad sube** (mejoras en hardware, kernels, algoritmos de entrenamiento e inferencia). Coste de "inteligencia por dólar" ha caído ~99 % en cinco años.
- **Paradoja de Jevons**: al bajar el precio por token sube la demanda, porque se desbloquean tareas que antes no eran rentables.
- **Límites**: cómputo, energía y, sobre todo, **datos**. Los datos fáciles ya se han consumido; los labs compran libros físicos para digitalizarlos, pagan a expertos para generar datos nuevos y usan los datos de uso de sus productos.
- **Open source**: permite que la comunidad optimice el modelo (eficiencia, tamaño); también se usa estratégicamente para "romper la escalera" a competidores. Rara vez compensa hacer fine-tuning propio: en semanas sale un modelo abierto mejor, salvo que tengas datos muy únicos.
- Alternativas al LLM (p. ej. *world models* de Yann LeCun): interesantes en teoría, pero lo que manda en el mercado es lo que **escala industrialmente** y exprime mejor los datos.

## Lo que un LLM "crudo" no hace (sin herramientas/harness)

- No busca la verdad: devuelve **lo más probable** según su entrenamiento.
- No sabe qué día es ni datos en tiempo real (cierre del IBEX, tiempo de hoy).
- No calcula bien más allá de pocas cifras.
- Olvida lo que queda fuera de su ventana de contexto.
- **No sabe lo que no sabe**: puede estar muy seguro estando equivocado (alucinaciones).
- No maneja grandes volúmenes de datos sin herramientas.

Sí puede, en crudo: resumir 80 páginas con tablas, proponer una estrategia de backtest a partir de un dataset o filtrar 30 papers según un criterio.

→ La sesión 2 explica cómo **herramientas, memoria, contexto y harness** convierten el LLM en un **agente**.

## Cómo evaluar modelos (y filtrar el hype)

- Distinguir tipos de benchmark:
  - **Fijos/públicos**: fáciles de "gamificar" o contaminar en entrenamiento.
  - **Arenas a ciegas** (votación humana): más fiables, tardan semanas en ser significativas.
  - **Agregadores** con exámenes privados, coste, velocidad y tamaño.
- Preguntarse siempre: ¿qué mide?, ¿quién lo mide?, ¿lo financia el propio lab?, ¿el examen es público o se ha filtrado?
- Referencias recomendadas: **LM Arena**, **Artificial Analysis**, **Epoch AI**.
- Lo mejor: probar el modelo en un **set privado propio** que nunca se haya publicado.
- Mirar la **frontera de Pareto coste–velocidad–inteligencia**, no solo la puntuación.
- Las cifras y nombres de modelos caducan en semanas: quedarse con **conceptos y tendencias**.

## Recursos

- Vídeos de 3Blue1Brown (Transformers, redes neuronales), Andrej Karpathy, canal de Carlos Santana (DotCSV) para la historia de la IA.
- Slides HTML interactivas de la clase en el foro.
