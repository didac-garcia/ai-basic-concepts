# Conceptos clave de IA

## Cómo responde la IA

- **Modelo:** el "cerebro" que responde. Unos son más potentes; otros, más rápidos y baratos. Cada modelo tiene su carácter: proactividad, verbosidad.
- **Contexto:** todo lo que la IA tiene delante en una conversación. Es limitado; si se llena, empeora.
- **Alucinación:** cuando la IA se inventa algo con total seguridad. Por eso hay que verificar.

## Comunicarse con la IA

- **Prompt:** la petición. Mejor con contexto, objetivo, formato y ejemplos.
- **Feedback:** corregir lo que falla en vez de empezar de cero.
- **Conversación nueva:** empezar limpio para no arrastrar contexto viejo. La memoria y AGENTS.md se vuelven a cargar solos. En Claude Code: `/clear`; `/compact` resume la conversación en lugar de vaciarla.

## Contexto persistente

- **Memoria:** lo que la IA recuerda de ti entre conversaciones.
- **AGENTS.md:** el contexto del proyecto, compartido por todo el equipo.

## Capacidades

- **MCP:** conector que permite a la IA trabajar en otra aplicación, como Jira. Lo que devuelve entra en el contexto.
- **Skill:** instrucciones guardadas para hacer un tipo de tarea siempre igual. Como una función: puede tener parámetros de entrada y retorna una salida.

## Trabajo autónomo

- **Agente:** la IA trabajando en varios pasos por su cuenta. Claude Code, Cursor, GitHub Copilot y OpenAI Codex son agentes: cada mensaje tuyo pone en marcha este bucle, aunque la respuesta solo necesite un paso. El texto que lees lo escribe siempre el modelo.
- **Subagente:** un agente al que otro agente le encarga una parte del trabajo. Trabaja con su propio contexto, así no llena el del agente principal.
- **Tareas programadas:** ejecuciones automáticas a una hora fija.
