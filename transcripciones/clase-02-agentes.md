# Clase 2 — De LLM a agente: el bucle agéntico, herramientas y ecosistema

> Taller de Herramientas de IA · 17/09/2026
> Segunda (y última) clase teórica. A partir de la 3, todo práctico.

## Objetivos

- Saber explicar y dibujar qué es un agente y su flujo.
- Mapear las herramientas que intervienen en el entorno de un agente.
- Saber cuándo usar un agente y cuándo no: no es magia, es una herramienta de software con límites.
- Consejos prácticos para las sesiones 3–9 y el hackathon.

## Qué convierte un chat en un agente

Recordatorio de la clase 1: un LLM base no sabe qué día es, calcula mal, olvida lo que sale del contexto y no sabe lo que no sabe.

**La clave técnica: tool calling / structured outputs.** Los modelos se entrenan para que, dentro de los tokens que predicen, generen una **salida estructurada** (JSON, llamada a función, comando) que un programa externo puede parsear y ejecutar.

- El modelo **no ejecuta nada**: solo genera la instrucción.
- El **harness (arnés)** lee esa instrucción, la ejecuta (Python, terminal, API…) y devuelve el resultado al modelo.
- Cada paso del bucle es **una llamada nueva al modelo base**, que relee todo el contexto.

### Ejemplo quant (demo de clase)
Encargo: a partir de una carpeta con CSV de precios diarios → calcular rentabilidad anualizada, volatilidad, máximo drawdown, generar gráfico, escribir informe en Markdown con comentario, y **comprobar que los datos son utilizables**.

Flujo del agente:
1. Planifica: "voy a ver qué contiene el CSV".
2. Inspecciona con un comando rápido de terminal.
3. Detecta que los datos están **desordenados** y los ordena.
4. Escribe y ejecuta un script de análisis en Python; si falla, lee el error y corrige.
5. Genera el gráfico y el informe (Markdown → PDF/DOC si se quiere).
6. Relee los resultados, verifica que cuadran y entrega.

> Un modelo antiguo habría pintado el gráfico mal con el CSV desordenado. **Hay que verificar siempre**.

### Reparto de responsabilidades

| Pieza | Qué hace |
|---|---|
| **Modelo (LLM)** | Decide en cada paso qué hacer (ejecutar código, crear archivo, parar…) |
| **Harness** | Bucle que lee la instrucción del modelo y la ejecuta según su configuración |
| **Intérprete/terminal** | Ejecuta cálculos, scripts, abre archivos |
| **Archivos** | Entrada, salida y **memoria** del agente |
| **Tú** | Encargo inicial, preparar la carpeta, decidir herramientas/permisos y **verificar el resultado** |

> El cálculo puede estar bien hecho pero no ser el que había que hacer. Cuanto más riesgo o recompensa tenga la tarea, más tiempo hay que dedicar a redactar el encargo y a revisar.

### Definición central

> **Un agente es un LLM dentro de un bucle que mira, explora, decide, planifica, actúa, comprueba si lo hecho está bien y vuelve a pensar.** Todo lo demás depende del entorno.

**¿Cuándo termina el bucle?** Cuando el modelo decide que ha terminado, **o** cuando el harness lo corta (el usuario lo para, un hook, un límite, sin tokens). *No* termina simplemente porque se llene el contexto: para eso existe la compactación.

## Contexto y compactación

- En un agente el contexto crece muy rápido: cada turno añade mensajes, llamadas a herramientas, outputs, logs de miles de líneas.
- **Compactación**: el harness resume, prioriza o guarda en archivos lo anterior y lo referencia. Los mejores harnesses (Claude Code, Codex, Cursor, Pi) ya apenas pierden contexto → con 1M tokens, memoria "casi infinita".
- Riesgo: una mala compactación puede perder detalles (p. ej. resumir un CSV y olvidar que estaba desordenado).
- **"Dumb zone"**: algunos modelos con 1M de contexto degradan a partir de ~120–200k tokens porque se entrenaron mayoritariamente con contextos más cortos. Gemini destaca en *recall* en toda la ventana (vídeo/audio largos). Hay benchmarks específicos de recall en contexto largo.
- Aunque la interfaz sea un chat (ChatGPT web), por detrás ya es casi siempre un agente.

## Herramientas: cuatro categorías

1. **Lectura**: archivos, carpetas, búsqueda web, bases de datos. En general segura, pero ojo con **prompt injection** (el mundo real es caótico e input no fiable).
2. **Escritura**: crear, editar, borrar archivos. Peligroso sin **control de versiones (Git)** o backups.
3. **Ejecución**: código y comandos de terminal.
4. **Sistemas de terceros**: APIs, correo, Slack, brokers, credenciales…

### Permisos
- Se pueden definir **whitelists/blacklists** de comandos, pedir confirmación, o dar acceso total.
- La confianza se gana como con un junior: más permisos → menos intervención y más autonomía, pero más riesgo.
- Existen modos automáticos en los que **otro modelo supervisa** si el siguiente paso es arriesgado y solo entonces pide permiso.

### Tres "enchufes" para conectar servicios
- **API** directa (el modelo genera los parámetros de la llamada).
- **CLI / terminal**: hoy lo más usado, porque todo sistema operativo funciona por terminal.
- **MCP (Model Context Protocol)**: protocolo universal popularizado por Anthropic. Se puede envolver un MCP o una API en una herramienta de terminal.

### Skills y hooks
- **Instrucciones**: el *system prompt* (del proveedor) y las instrucciones de usuario/proyecto (p. ej. `CLAUDE.md`, `AGENTS.md`). Problema: si se pasa todo en cada turno, se infla el contexto.
- **Skills**: instrucciones sobre cómo usar una herramienta que se cargan **de forma dinámica**. En cada turno solo se pasa el título y un mini-resumen; el modelo carga los detalles cuando los necesita (**descubrimiento progresivo**).
- **Hooks**: código que se dispara antes/durante/después de una acción del agente (verificador, backup, log, bloqueo…).

## Por qué los modelos razonan ahora: RLVR

- *Chain of thought*: antes se pedía en el prompt "piensa paso a paso" (era del *prompt engineering*). Ahora el modelo genera solo esos pasos.
- **RLVR (Reinforcement Learning with Verifiable Rewards)**: en post-training se generan cientos de miles de tareas con **trayectorias de pasos intermedios** y recompensas verificables por paso. Se premian pasos correctos aunque no se llegue a la solución final. También se entrenan **modelos verificadores** que puntúan pasos intermedios.
- Resultado: modelos que saben **descomponer** problemas, **verificar** y elegir trayectorias (como un ingeniero), muy buenos generando código, llamadas a APIs y outputs estructurados.
- Límite: en tareas **difíciles de verificar** (subjetivas, de largo plazo, como "¿le gustará el informe al cliente?") la señal de recompensa es débil/*sparse* y el modelo mejora menos.
- Los labs han reentrenado los modelos para que internalicen el ciclo agéntico de verificación incluso sin harness (preocupación de *safety*: razonamiento no legible).
- Desde finales de 2025 los modelos son realmente competentes (incluso superhumanos) usando herramientas y harnesses → paso del *vibe coding* a la **programación agéntica** seria. Este taller es, en el fondo, un taller de programación agéntica.

> Si solo pides cosas al agente sin leer lo que hace, en qué falla o en qué pierde el tiempo, acabarás mal. Hay que entender lo que pasa.

## Memoria: ¿dónde está lo que "recuerda" el agente?

- Cuando cierras Claude Code y lo abres mañana, lo que recuerda del proyecto está **en archivos** (historial de conversación, notas, ficheros de instrucciones), **no en los pesos**.
- Los pesos son solo la función matemática entrenada; se usan para leer los archivos.
- El *caching* del proveedor no es memoria: es una optimización de cómputo.

## Elegir el ecosistema: capas

- **Entornos/IDE**: Cursor, VS Code, Antigravity, Copilot.
- **Agentes en terminal**: Claude Code, Codex CLI, Cursor CLI, Antigravity CLI.
- **Agentes/frameworks open source**: LangGraph, Pi, Hermes, OpenCode, OpenClaw… (leer el código de Codex o Pi en GitHub es la mejor forma de entender un agente).
- **Modelos**: entender benchmarks y desarrollar intuición/confianza sobre para qué sirve cada uno.
- **Inferencia/coste**: GPU propia, servidor de empresa, API o suscripción.
- La interfaz importa poco: un agente puede llamar a otro (Claude Code es solo un comando de terminal).

### Workflow vs agente
- **Workflow (flujo prefijado)**: si tienes claros los pasos, no necesitas un agente; basta con funciones de código que llamen al modelo en puntos concretos (lo que hacían n8n/Make). Tú eliges los pasos; el modelo los rellena.
- **Agente**: el modelo explora, decide qué pasos y herramientas usar y tiene libertad de acción. Los agentes en producción viven dentro de un grafo con "raíles" para que no se descontrolen.
- Se verá en la clase de la biblioteca quant (workflow) y en la del auto-researcher (agente).

## Criterios prácticos para elegir modelo/herramienta

- **Calidad, coste, tiempo, datos y uso permitido**. No uses un modelo de frontera para ordenar un CSV; sí para evaluar el riesgo de una inversión.
- Ejemplo de coste: primer borrador de las slides = 150k tokens de entrada + 8k de salida ≈ 2 $; con ~15 iteraciones ≈ 30 €. Compensa si ahorra una semana.
- Tareas triviales (cambiar un color/texto) → modelo pequeño y rápido.
- **API vs suscripción**: una suscripción de 200 $ puede equivaler a miles de $ en tokens de API; por eso casi todos usan suscripción. Los labs lo aceptan como marketing y captura de datos (y a veces lo recortan).
- **Datos y compliance**: depende del acuerdo con el proveedor (retención cero, enterprise), del país (en la UE, datos de terceros solo en servidores europeos que cumplan normativa) y de la política de tu empresa.
- **Riesgo de proveedor**: adquisiciones y cambios de política pueden cortar el acceso a un modelo de un día para otro → tener siempre **plan B** con el que ya estés familiarizado.
- **Destilación**: entrenar un modelo con datos sintéticos generados por un modelo mejor. Solo funciona de modelo mejor a peor; no supera al original salvo que se añadan datos nuevos.

## Ideas clave para llevarse

1. Un agente, por complejo que sea su código, es **un bucle que mira, decide, actúa y comprueba**.
2. **Eres 100 % responsable** del output y de las acciones del agente ("lo borró Claude Code" no es excusa). Verifica pasos intermedios, herramientas usadas y resultados.
3. No confíes ciegamente en ninguna herramienta ni proveedor; el sector cambia cada semana.

## Info sobre el hackathon (según la clase)

- Tamaño de equipo y normas decididos de antemano (publicados en el foro).
- El tema se dará el día antes o unas horas antes; puede haber un *twist* el mismo día.
- Habrá licencias mínimas de alguna herramienta; una suscripción de ~20 € basta para uno o dos días.
- El problema buscará **innovación reutilizando los conceptos de las clases 2–9**, no fuerza bruta de tokens. Librerías open source útiles: LangChain, LangGraph, LlamaIndex.
- Herramientas para el taller: Git, Python/Node y el agente de código que prefieras (Claude Code, Codex, etc.).
