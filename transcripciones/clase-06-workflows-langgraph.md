# Clase 6 — Workflows y orquestación con LangGraph: newsletter / informe automático

> Taller de Herramientas de IA · 21/10/2026
> Formato hackathon: ~45 min construyendo + demos de los alumnos.

## Caso de uso de la sesión

Construir un **flujo automatizado** que genere una **newsletter / informe periódico** a partir de fuentes elegidas:

- Ingerir datos: **numéricos** (tipos de interés, Euribor, bonos, inflación…) y/o **texto** (titulares, noticias).
- Procesar cada tipo de dato con la herramienta adecuada: **código Python determinista** para números; **LLM con salida estructurada** para extraer información de noticias.
- Pasar por nodos de **clasificación / intención / filtrado** (se pueden usar embeddings de la clase 5).
- Generar el informe final y que **un humano lo revise y apruebe** (*human-in-the-loop*).
- Opcional: un agente en vez de un flujo; añadir un **frontend** para visualizar el grafo, depurar y evaluar resultados.

El repo de la clase trae mini-herramientas de comprobación en Python y extras (búsqueda web con **Tavily**, más cálculos).

## Ecosistema LangChain

| Librería | Nivel de abstracción |
|---|---|
| **LangChain** | Primera librería: piezas sueltas (componentes, integraciones). Lienzo libre, menos restricciones de diseño. |
| **LangGraph** | Punto intermedio, centrado en **grafos**: nodos + aristas (*edges*) que definen el flujo de datos. Sirve tanto para flujos fijos como para agentes en bucle donde el LLM decide. |
| **Deep Agents** | Mini-harnesses con todas las piezas ya montadas. |
| **LangSmith** | **Tracing**: guarda y visualiza los pasos intermedios del grafo y permite ejecutar tests. |

- Un grafo de LangGraph se puede programar "a pelo" (un `while` con condiciones), pero la librería da las primitivas para hacerlo en pocas líneas.
- LangGraph puede **dibujar el grafo** automáticamente.
- Recursos: LangChain Academy, documentación oficial, muchísimos vídeos.
- Alternativas: LlamaIndex y muchas otras. Probar varias y quedarse con la que mejor documentación/estética/dominio tenga.

### Tipos de grafo
- **Lineal**: pasos fijos.
- **Con bucles**: repetir pasos hasta cumplir una condición.
- **Con decisión del LLM**: el modelo decide a qué nodo ir y qué herramienta usar.

> **LangGraph = raíles**: defines de antemano los bucles y caminos por los que dejas moverse al modelo.

## Workflow (LangGraph) vs agente libre (Claude Code, Codex…)

- Los agentes actuales pueden montar dinámicamente flujos parecidos (sub-agentes, "agent as a tool", "workflow as a tool", modos que generan flujos programáticos sobre la marcha).
- **Para explorar y hacer demos** vale cualquier agente libre.
- **En producción** interesa **reproducibilidad, cierto determinismo, tiempo y coste acotados** → orquestadores de flujos como LangGraph.
- Benchmark de un alumno: el flujo en LangGraph gasta **muchos menos tokens por informe** que un agente libre, que puede irse a ejecuciones de 15 min–1 h en tareas sencillas y costar muchísimo más.
- Sin un set de evaluación real (inputs/outputs esperados) las comparaciones son solo estimaciones.

## Buenas prácticas surgidas en las demos

- **Coste y validación** son los puntos críticos donde más importa el humano.
  - Evitar búsquedas repetidas; optimizar llamadas a APIs (se agotan cuotas gratis rápidamente).
  - Validar las noticias: con temas muy de nicho el modelo puede **inventar noticias** que no son ciertas.
- **Convertir lo determinista en determinista**: pedir al modelo que, además del resultado, genere un **script reutilizable** (p. ej. el scraper) para ejecutar muchas veces sin gastar tokens.
- **Guardar históricos** de inputs y outputs del informe para evaluar cambios (otro modelo, otro componente) de forma objetiva.
- **Usar la suscripción como API** (proxy) para flujos programados y no pagar API aparte.
- **Esfuerzo de razonamiento**: en algunos modelos pasar de *High* a *Max* apenas mejora y cuesta mucho más (ver benchmarks como CursorBench). Usar *Max* puntualmente, p. ej. una pasada final sobre el spec antes de implementar. Un modelo más inteligente a veces gasta **menos** tokens porque resuelve antes.
- Los modelos funcionan peor cuanto más **fuera de su distribución de entrenamiento** está la tarea (ej. ajedrez 3D con reglas inventadas): darles skills/reglas explícitas.
- Para scraping de webs sin API o con autenticación: navegador headless conectado al agente (Playwright, browser-use, *computer use*).

## Ejemplos de demos

- **Brief de mercados** ampliado a EE. UU., Europa y Asia: gráficos semanal/mensual/anual con máximos y mínimos, titular que explica el movimiento de cada activo, inflación vs índices, PIB, bono a 10 años y mensaje clave final.
- **Informe semanal de cartera**: exposiciones y riesgos, trayectoria, cartera alternativa con ideas, verificación con métodos indicados; programado semanalmente y enviado al móvil (consumo optimizado ~11 % de la cuota semanal).
- **Newsletter de papers**: buscador sobre arXiv, SSRN y Google Scholar (economía/finanzas/trading) → agregador → clasificador con *score* de relevancia → web con los papers de la semana y enlaces a la fuente.
- **Daily brief de relative value** de banca europea: macro EE. UU./Europa, noticias y comparación entre pares.
- **Benchmark LangGraph vs agente libre** (tokens y coste por informe).

## Ideas de herramientas útiles para quants

- Resumir automáticamente los **informes diarios pre-apertura** de bancos (PDFs de contexto de mercado).
- Agente que vigila continuamente **papers** (Google Scholar, arXiv, SSRN), también en otros idiomas (chino, ruso) con avisos traducidos.
- Una estrategia con *edge* pierde parte de su ventaja al hacerse pública: de ahí el valor de vigilar lo que se publica.
- Automatizar tareas de UI repetitivas (p. ej. generar facturas) con *computer use* en lugar de pagar comisiones por automatización.
- **Pagos agénticos**: exponer datos propios tras una pasarela de pago por consulta para agentes.

## Reflexiones del debate

- La inteligencia del modelo empieza a saturar para el usuario medio; el diferencial (*moat*) está en los **datos** y el **conocimiento del dominio**, no en el modelo ni en el código (que se comoditizan).
- Hoy no se revisa todo el código línea a línea: se revisa lo **crítico** (lo que puede romperse, lo peligroso y lo que más valor aporta al negocio).
- **Bots de trading**: si alguien necesita venderte su bot o curso, nunca fue rentable. Lo difícil no es programarlo, sino la metodología, detectar errores estructurales y desplegarlo. En la práctica la IA se usa sobre todo para **ingesta y filtrado de datos, scraping y señales**; la ejecución (HFT) es otro mundo.

## Idea clave de la sesión

Entender el concepto de **workflow**: grafos, nodos, aristas, grandes pasos, cómo modificar cada paso y su impacto en **coste y tiempo**, aplicando lo visto en las clases teóricas sobre agentes.
