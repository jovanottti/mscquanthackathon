# Clase 3 — Primeros pasos con agentes de código: repo, contexto, AGENTS.md, skills, tests y hooks

> Taller de Herramientas de IA · 24/09/2026
> Primera clase práctica. Objetivo: que todos partan de una base práctica común trabajando con un agente sobre un repo.

## Herramientas para empezar (opciones gratis o baratas)

- **Cursor** (tier hobby gratis, incluye *Composer*, modelo pequeño y muy rápido; con 20 $/mes acceso a casi todos los modelos).
- **OpenCode** (harness open source tipo Claude Code; ofrece modelos gratis temporalmente; permite modelos locales o APIs de terceros).
- **Antigravity** / Google AI con cuenta educativa.
- **Codex** (ChatGPT free incluye algunos usos).
- **VS Code + GitHub Copilot** (plan educativo).
- Recomendación: probar gratis qué interfaz gusta más y después pagar ~20 $/mes: las suscripciones de Claude, ChatGPT y Cursor están muy subvencionadas (pagas 20 y obtienes el equivalente a cientos en API). "20 $ es tener el mejor tutor 24/7".
- Hay librerías que permiten usar la suscripción como si fuera una API (vía OAuth) para construir agentes propios.
- En clase se usan modelos baratos/rápidos a propósito, para ver sus fallos; con un modelo de frontera casi no aparecen problemas.

## Estructura de la sesión

1. Bucle básico de exploración de un repo.
2. Limpieza de datos.
3. Tarea más ambigua.
4. Tests y hooks.
5. Reto ambicioso con un modelo más grande.

Se trabaja sobre una **plantilla de GitHub** del profesor (clonar con `git clone`) con un CSV de precios, referencias y reglas.

## Trabajar siempre en un repo versionado

- **Repo** = carpeta con control de versiones Git.
- Los agentes son probabilísticos y pueden equivocarse → trabajar **dentro de una carpeta acotada (sandbox)** y **versionada**, para poder volver atrás (`git restore`, commits).
- Git como **red de seguridad**: guardar puntos de control, ramas para probar caminos distintos, compartir.
- Hacer `git commit` y `git push` con frecuencia; los buenos modelos son expertos en Git y te lo explican.
- Hábito del profesor: **tratar el conocimiento como código**. Toda su vida (trabajo, side projects, eventos, papers) organizada en carpetas con control de versiones, que un agente puede leer → *second brain*.

## El bucle en la práctica: explorar el repo

- Prompt básico: "¿qué hay en este repo?". El agente razona, busca archivos, lee fragmentos, ejecuta comandos (p. ej. contar líneas del CSV), vuelve a razonar y responde.
- **Un README cambia mucho la respuesta**: acota las hipótesis del agente. Sin README la respuesta es más aleatoria.
- **Vueltas del bucle**: cada vez que el agente razona es una llamada al modelo con todo el contexto. Los modelos modernos lanzan muchas acciones en paralelo antes de volver a pensar. Modelos pequeños dan más vueltas; los grandes pueden ir "a tiro fijo".
- El **mismo modelo con distinto harness** (Cursor, Codex, OpenCode terminal/desktop) puede dar respuestas distintas.
- Terminal vs IDE/"Agents Window": la terminal presupone soltura; las apps de escritorio son más amigables. El profesor ya casi no abre el IDE: trabaja en la ventana de agentes con *preview* de cambios y revisa en las PR.

## Lección clave: la ambigüedad produce resultados distintos

**Ejercicio**: todos calculan la **volatilidad anualizada** del CSV con un prompt de dos frases.
Resultado: varias respuestas distintas (≈0,59 / 0,70 / 0,72…), y también en el Sharpe ratio.

¿Por qué?
- Los **datos están sucios** y cada agente los limpia/ordena de forma distinta.
- Decisiones no especificadas: retornos simples vs logarítmicos, 252 vs otro número de días, cómo tratar huecos…

> **El agente hace lo que dice o ve en el repo, no lo que tú estás pensando.**
> El resultado depende de cuatro piezas: **modelo** (y su entrenamiento), **harness**, **contenido del repositorio** y **contexto del mensaje**.

Ninguna respuesta está "mal": simplemente quedaron **ambigüedades sin resolver**.

### Técnica: pedir preguntas de clarificación
- Terminar los prompts con **"Ask me any clarification questions"** (o "hazme preguntas de clarificación antes de empezar").
- El agente propone opciones (suele poner primero la recomendada) y puedes pedirle que te las explique. Elegir distintas opciones lleva a resultados distintos: cada problema es un **árbol de caminos posibles**.
- Dar contexto concreto: qué librería, método o protocolo usar; enlaces a documentación o artículos. Más contexto → más alineado con tus objetivos (ojo: si tu hipótesis es errónea, el agente la seguirá). Conviene prototipar y discutir caminos con el modelo antes de ejecutar.

### Usar el agente para aprender
- Pedirle que explique cada opción "como si no supiera nada". La fricción para aprender es casi nula, sobre todo en dominios verificables (código, matemáticas) donde puedes ejecutar y comprobar.
- Se puede clonar el repo de alguien a quien admiras y preguntarle al agente hasta entenderlo.
- Aviso: no abusar; hablar más con LLMs que con personas puede ser poco sano.

## Memoria y reproducibilidad

- En un chat nuevo, ¿qué sabe el agente de la volatilidad calculada antes? Depende:
  - Solo lo que quedó **escrito** (logs, outputs, archivos de memoria en la carpeta).
  - Algunos harnesses tienen **memoria propia** (notas internas, búsqueda semántica) fuera de la carpeta.
  - Con permisos amplios, puede **buscar archivos con nombres similares** en otras carpetas.
- Riesgo en experimentos: crees que un resultado es reproducible pero el agente ha leído el resultado anterior. **Leer las trazas intermedias** y, para evaluaciones, usar sandbox y desactivar memoria.

## AGENTS.md: instrucciones del proyecto

- Archivo en la raíz del repo con **convenciones, protocolos y aprendizajes** del proyecto. El agente lo lee **siempre, en cada sesión y antes de cada petición** (el README solo si quiere).
- Lo leen Codex, Cursor, OpenCode, Copilot y ahora también Claude (antes `CLAUDE.md`, a veces con un `@AGENTS.md` dentro). Recomendación: usar **`AGENTS.md`**.
- Efecto: respuestas mucho más **reproducibles** entre chats e incluso entre modelos.
- Buenas prácticas:
  - Ir guardando ahí los **aprendizajes** (errores que no quieres repetir).
  - Escribir en **positivo** ("haz X") en lugar de negativo ("no hagas Y"), sobre todo con modelos pequeños.
  - En proyectos grandes, **AGENTS.md anidados** por carpeta (código, extensión, research…), coherentes entre sí; el global puede apuntar a los locales. Si se contradicen, el agente pierde tiempo o supone.
  - Mantenerlo corto: se carga en cada turno y un AGENTS.md enorme consume el contexto útil.

## Skills vs AGENTS.md

| | AGENTS.md | Skills |
|---|---|---|
| Alcance | Un proyecto/carpeta | **Globales**, reutilizables entre proyectos y entre herramientas |
| Carga | Siempre, en cada turno | **Dinámica**: solo nombre + resumen; el agente carga el detalle si le sirve |
| Uso | Convenciones del proyecto | Flujos de trabajo reutilizables |

- Se invocan con `/` en muchas herramientas. Ejemplos del profesor: transcribir audio/vídeo con Gemini; buenas prácticas de código; **handoff** (resume la sesión en un `.md` para pasarla a otro agente/herramienta).
- Las skills son una especie de **pseudocódigo/instrucciones en pasos** para guardar flujos de trabajo; también se pueden crear herramientas que ejecuten código determinista.
- Recurso: cursos gratuitos de Anthropic sobre buenas prácticas para crear y compartir skills.

## Tests y hooks

- **Tests**: código que ejecuta el programa con datos de prueba y comprueba un resultado esperado. Detectan **regresiones** (cambios de un compañero, datos corruptos, bugs). Son rápidos y deterministas y dan confianza al agente de que no ha roto nada. El agente puede escribirlos si le describes qué debe dar.
- **Hooks**: acciones automáticas que se disparan cuando ocurre algo (p. ej. ejecutar los tests antes de hacer commit/compartir código, comprobaciones de seguridad). Evitan depender de que alguien "se acuerde".
- Ubicación típica: `.cursor/hooks`, `.claude/settings.json`, configuración de Codex; pregúntale al agente dónde los guarda su harness.

## Resumen

- Flujo de trabajo: **describir la tarea → ver el plan → cuestionarlo / pedir explicaciones → ejecutar → verificar**, aprendiendo durante el proceso.
- Conceptos: repo versionado, README, **AGENTS.md**, **skills**, **tests**, **hooks**.
- La mejor forma de aprender agentes es usándolos con retos exigentes y comparando modelos.
- Próxima sesión (4): implementar un Transformer en NumPy.
