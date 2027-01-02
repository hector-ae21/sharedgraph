---
title: Política de privacidad
description: Qué datos guarda Sharedgraph en tu equipo, qué envía y a quién.
---

Esta política se aplica al comando Sharedgraph, a su servidor MCP y a la extensión de VS Code.
La publica Hector Arrechea (hector-ae21). Última actualización: 2 de enero de 2027.

<a id="summary"></a>
## Resumen

Sharedgraph no necesita cuenta y no tiene telemetría, analítica ni publicidad. El autor no opera
ningún servidor para Sharedgraph ni recibe datos de él. Los datos solo van a los servicios que
elijas.

<a id="data-kept-on-your-computer"></a>
## Datos que se guardan en tu equipo

Sharedgraph los guarda en `~/.sharedgraph/`, o en la carpeta que indique `SHAREDGRAPH_HOME`:

- los ajustes (`config.yml`);
- copias de almacenes y grafos, y lo que un motor guarda para construirlos;
- ficheros temporales de construcción, y las copias de proyectos que hace `measure`;
- las carpetas donde tienes tus proyectos, y notas de lo que instaló `setup` y de las
  actualizaciones en segundo plano;
- ficheros de bloqueo, que contienen un número de proceso y el nombre del equipo;
- copias de seguridad de los ficheros de configuración de los agentes, hechas antes de que
  Sharedgraph los cambie;
- contadores locales en `stats.json`.

Los [contadores locales](configuration.md#local-counts) guardan, de cada proyecto, su nombre, el
número de preguntas por comando, cuándo se usó su grafo por última vez, y el commit, la fecha de
construcción y el tamaño de ese grafo. También guardan la fecha en que empezó el recuento. No
guardan el texto de ninguna pregunta ni nombres de símbolos. `stats: false` en `config.yml` los
desactiva, y `sharedgraph stats --reset` los borra.

La extensión de VS Code solo guarda los últimos commits para los que te avisó de que el grafo iba
atrasado.

<a id="data-sent-and-to-whom"></a>
## Datos que se envían, y a quién

| Datos | Destinatario | Cuándo |
| --- | --- | --- |
| El grafo, su informe cuando existe, sus metadatos (dirección del proyecto, rama, commit, fechas, motor, política de modelo, nombres de paquetes) y la firma opcional | Tu almacén, el repositorio Git que elijas | `publish` y `sync` |
| Los ajustes del almacén, el README y la tarea programada | El almacén | Los comandos que cambian el almacén |
| La ruta del proyecto, y la credencial que Git ya tiene para ese servidor, o `SHAREDGRAPH_READ_TOKEN` cuando está definida y el proyecto está en el servidor del almacén | La API del servidor GitHub, GitHub Enterprise o GitLab del proyecto, por HTTPS | Solo para un proyecto que sigue sus [ramas protegidas](../guides/protected-branches.md): en `sync`, y en `publish` de una rama distinta de la de la lista |
| Peticiones normales de Git, con tus propias credenciales de Git | Los servidores Git de tus proyectos y almacenes | Al leer o descargar proyectos y grafos |
| El contenido de los documentos, artículos e imágenes confirmados | Google Gemini o Anthropic Claude | Solo si la política de modelo del proyecto es `gemini` o `claude` y das tu acuerdo. Por defecto es `none` |
| Las preguntas de tu fichero de preguntas, y lo que Claude Code lee del proyecto y de su grafo para responderlas | Anthropic, a través de Claude Code | Solo con [`measure`](commands.md#sharedgraph-measure), tras tu acuerdo |

Los commits del almacén llevan el nombre y el correo de autor de Git configurados en el equipo, o
`sharedgraph` y `sharedgraph@localhost` cuando no hay ninguno.

Google y Anthropic tratan lo que reciben según sus propias políticas:
[Google](https://policies.google.com/privacy) y
[Anthropic](https://www.anthropic.com/legal/privacy). Con la política `local`, el contenido se
queda en tu equipo.

<a id="personal-data-in-a-graph"></a>
## Datos personales en un grafo

Un grafo contiene nombres de ficheros, funciones y tipos, y lo que añade el motor, como los
comentarios. No tiene código fuente. Puede contener datos personales si el código los contiene. El
[escaneo de secretos](../guides/secrets.md) busca secretos, no datos personales. Quien puede leer
el almacén puede leer el grafo.

<a id="your-choices"></a>
## Tus opciones

- Mantén la [política](../guides/privacy-and-models.md) `model` en `none` o `local`, o rechaza la
  pregunta antes de que se envíe nada.
- Pon `stats: false` para detener los contadores locales.
- [Quita un proyecto o un grafo](../guides/remove-a-project.md) de un almacén con
  `sharedgraph remove`.
- Borra la carpeta de Sharedgraph para borrar lo que Sharedgraph guarda en tu equipo.

Las copias que otros descargaron, o que conserve un servidor Git o un proveedor de modelos, quedan
fuera del control de Sharedgraph.

<a id="retention"></a>
## Conservación

Los datos de tu equipo permanecen hasta que los borres. Los de un almacén permanecen hasta que tú
o quien lo administra los quite, y el servidor del almacén puede conservar copias.

<a id="other-programs"></a>
## Otros programas

Git, graphify, codebase-memory-mcp, el servidor Git y tu agente de código tienen sus propias
políticas. Lo que un agente pregunta al servidor MCP se responde a ese agente, así que las
respuestas llegan a él y al modelo que use.

<a id="changes"></a>
## Cambios

Los cambios se publican en esta página. Su historial está en el
[repositorio](https://github.com/hector-ae21/ai_sharedgraph).

<a id="contact"></a>
## Contacto

Escribe a [support@harrechea.dev](mailto:support@harrechea.dev). Para informar de un problema de
seguridad, consulta [Seguridad](../concepts/security.md).
