# Clase 7 — De prototipo a producto: desplegar una herramienta quant

> Taller de Herramientas de IA · "Quant data desde el lado producto"
> La clase más parecida al hackathon: en ~55 min construir **y desplegar** una herramienta y pegar el **link** en el chat. Después, defensa de algunos proyectos.

## Idea central

> **Si solo funciona en tu ordenador, es un script (un prototipo), no un producto.**

- Para compartir algo con un compañero, tu jefe, un entrevistador o un familiar, tiene que estar **desplegado** y accesible desde cualquier sitio, sin depender de tu ordenador encendido.
- Un producto: autocontenido, entendible, fácil de usar, que **resuelva un problema concreto para alguien** concreto.
- Para muchas tareas (scraping, análisis puntuales) basta con un script; cuando la herramienta es útil y quieres escalarla y recibir **feedback real**, necesitas un producto.
- Hoy el código tiene cada vez menos fricción; el profesor dedica ~**90 % de su tiempo a testear**: comprobar que se cumplen los casos de uso, que el público objetivo lo entiende y sigue un flujo lógico. Ahí es donde aportas valor.

## El encargo (modelo del hackathon)

- Repo de ejemplo del profesor: página que **ingiere datos**, usa un **LLM para resumir** parte de ellos y genera un informe (datos macro de España a lo largo del tiempo). Se puede replicar o hacer algo propio y más ambicioso.
- Temática libre relacionada con el máster; **puntos extra por combinar módulos anteriores** (scraping, agentes, RAG, workflows, LLMs).
- Objetivo de aprendizaje (no el caso quant en sí): el **flujo de despliegue a producción**:
  - Gestión de **secretos** y variables de entorno.
  - **Git** y versiones; ramas y pull requests si se trabaja en equipo.
  - **Despliegue / integración continua (CI/CD)**: cada push despliega una nueva versión.
  - Comprobar que **los tests pasan** y que lo que funcionaba antes sigue funcionando.
- Todos deben enviar un link, aunque el despliegue falle.

## Dónde desplegar

- **Vercel** (lo más cómodo; despliegue automático al hacer push a `main`; tier gratuito, caro al escalar). Se le puede dar acceso solo a repos concretos.
- Alternativas gratuitas: pedir al agente "alternativas a Vercel con plan gratuito"; **GitHub Pages** (para portfolios/CV estáticos); Google Cloud; otros hostings.
- **VPS barato** (p. ej. Hetzner, ~5 €/mes) cuando necesitas más: base de datos propia, archivos, servicios. Se puede instalar un agente con acceso SSH que vigile periódicamente que todo funciona.
- Vercel puede quedarse corto al combinar bases de datos y servicios externos.

## Seguridad en producción (imprescindible)

- **Nunca** subir API keys al repo ni exponerlas en el frontend (JS/HTML). Usar **variables de entorno secretas** y llamar a las APIs **solo desde el backend**.
- **Límites de uso** (por hora/día/usuario) en cualquier herramienta pública que consuma tokens: si no, cualquiera, o bots, te puede fundir el presupuesto.
- **Autenticación** cuando los datos son sensibles o internos.
- Internet está lleno de bots que buscan fallos automáticamente.

## Conectores: dar al agente acceso al mundo real

- Un **conector** (API, MCP, CLI) da al agente acceso a servicios: Vercel, Cloudflare, Datadog, bases de datos, data lakes…
- Con conectores, el agente puede automatizar el despliegue, revisar si ha fallado, consultar métricas, etc. "No es lo mismo mi Claude Code que el tuyo": depende de las herramientas y credenciales que tenga.
- Patrón avanzado: un sistema de tareas compartido (vía MCP) como **fuente de verdad** para que varios agentes se coordinen y tú sigas su progreso.

## Evaluación sistemática (consejo repetido)

- Para cualquier solución con LLMs (agentes, RAG, scraping, clasificación), crea un **set de evaluación**: un CSV con preguntas/inputs y las respuestas esperadas, revisadas a mano (puedes ayudarte de un modelo más potente).
- Empieza con evaluación manual (10–20 casos) y luego **sistematiza** (aumenta N).
- Así sabes si cada nueva versión **mejora de verdad o es azar**, y puedes pedir al agente que optimice contra ese benchmark.
- Además, el agente genera tests para las distintas partes de la app.

## Testing con agentes

- Los modelos tienden a crear muchos tests triviales o "hardcodeados" que no detectan errores reales.
- **Mutation testing**: modificar aleatoriamente el código (p. ej. `>=` por `==`) y comprobar que algún test falla. Si los tests siguen pasando, no sirven. Relacionado con *fuzzing* y *chaos testing* (añadir latencias, tumbar bases de datos…), muy usados en sistemas de trading.
- **Verificación formal** y herramientas que validan sistemas distribuidos.
- Preparar entornos (desarrollo, staging, pre-prod) para que el agente pueda **probar por su cuenta**, incluida la UI (navegación automática, pruebas móvil).

## Consejos para el hackathon

- **Sé consciente del tiempo (*time-aware*)**: si quedan 10 minutos, tareas pequeñas e incrementales; díselo también al agente para que ajuste el alcance.
- Ajustar el **esfuerzo de razonamiento**: en *Max* el modelo puede tardar muchísimo en tareas largas; para iterar, nivel medio/alto o modo rápido.
- Tener la **versión base desplegada pronto** y luego iterar (añadir IA, agente, scraping, RAG…).
- **Defensa**: hay que saber explicar el objetivo, el proceso, qué herramientas y modelos se usaron, qué problemas surgieron y cómo se resolvieron. Si no sabes explicar para qué sirve lo que has hecho, la nota será baja aunque funcione.
- Itera con feedback: envía la herramienta a alguien, pregunta si se entiende, si es útil y si ha encontrado fallos, y mejora. Repite el bucle **planificar → construir → desplegar → probar → corregir**.

### Información sobre el formato del hackathon (según la clase)
- Probablemente **24 horas** para el núcleo del problema.
- Unas horas antes o durante la sesión, un **twist / bonus** con nuevos requisitos que marcará la diferencia de puntuación.
- **Defensa** del trabajo en la sesión.
- Probablemente **en grupos** (de 2–3, posiblemente aleatorios; por confirmar en el foro): habrá que coordinarse, repartir trabajo y que cada uno sepa explicar su parte.
- Problema con temática + requisitos **poco descriptivos a propósito**, con margen de interpretación.
- Será un proyecto distinto al de Fundamentos de Python. Habrá premios.

## Ejemplos de proyectos desplegados en clase

- **Dashboard de load testing** de servicios conectado a Datadog vía agente (con autenticación; construido y desplegado en <30 min).
- Informe macro ampliado con **Treasuries de EE. UU. e inflación**.
- **Observatorio electoral**: programas de partidos con RAG para preguntar y obtener el fragmento fuente; idea de añadir sentimiento en X.
- **Analizador de empresas** con ratios principales y chat (problema: demasiado restrictivo cuando no tiene información → ajustar y que diga "no lo sé").
- **Relative value** entre bancos europeos (p. ej. UniCredit vs Intesa Sanpaolo): vista técnica para el PM, gráficos, comparación con su varianza, glosario; datos de Yahoo; muchos tests por la matemática; límite de uso en el chatbot.
- **Simulador de opciones** (call, put, straddle): evolución del valor según subyacente y tiempo, escenarios vía chat ("pasan tres días") con explicación del resultado; API key solo en backend; deploy automático en Vercel.
- Web de **apuntes de derivados** en español para estudiar.

## Otras ideas de la clase

- **Bottleneck organizativo**: el eslabón más lento marca la velocidad; quien tiene mucha palanca con IA debe ayudar a formar a su equipo.
- Artifacts interactivos (fórmulas con sliders, visualizaciones) van a cambiar la educación.
- Blog recomendado: *"If your team is too busy doing their normal work to experiment with AI, they are preparing to be replaced"* (Geoffrey Huntley, creador del *Ralph loop* para agentes de larga duración).
- Algunas empresas (p. ej. un gran banco de inversión) restringen herramientas propietarias por coste y compliance: medir el **retorno por token**, no el gasto.

## Próxima clase

Construir un **auto-researcher**: primer harness para investigación autónoma, posiblemente en grupos.
