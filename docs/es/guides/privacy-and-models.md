---
title: Privacidad y modelos
description: Qué sale de tu equipo cuando Sharedgraph construye y comparte un grafo.
---

El motor lee el código en el equipo que construye. Con graphify, un modelo, cuando el proyecto
nombra uno, lee los documentos, artículos e imágenes del proyecto. Cada proyecto tiene una
política `model` en el almacén, y nada va a un modelo salvo que esa política lo permita. Por
defecto es `none`.

| `model` | Quién lee los ficheros | Necesita |
| --- | --- | --- |
| `none` (por defecto) | Nadie: solo se analiza el código | Nada |
| `local` | Un modelo servido por [Ollama](https://ollama.com) en el mismo equipo | `graphifyy[ollama]`, y `OLLAMA_MODEL` para elegir el modelo |
| `gemini` | Google Gemini | `graphifyy[gemini]`, `GEMINI_API_KEY` |
| `claude` | Anthropic Claude | `graphifyy[anthropic]`, `ANTHROPIC_API_KEY` |

Un modelo que un motor no puede usar se rechaza por su nombre: codebase-memory-mcp solo admite
`none`.

<a id="set-the-policy"></a>
## Define la política

```console
sharedgraph add https://github.com/acme/app.git --model gemini
```

O edita `model` en [`sharedgraph.yml`](../reference/configuration.md#sharedgraph-yml), para el
almacén o para un proyecto. Una política nueva se aplica cuando la rama se mueve, o con
`sync --full`.

<a id="before-content-leaves-the-computer"></a>
## Antes de que el contenido salga del equipo

`gemini` y `claude` envían contenido fuera del equipo y pueden costar dinero. `build` y `sync`
listan los ficheros confirmados que se pueden enviar, antes de los patrones de exclusión, y no
envían nada sin `--yes`. `build` además pregunta cuando hay una persona.

```text
project: github.com/acme/app at d52eb9b774
engine: graphify, model: gemini
committed files: 5 (581 bytes), minus: *.svg, *.lock, package-lock.json, pnpm-lock.yaml, *.min.js, dist/**, build/**
The content of these files may be sent to the gemini model: src/app.js, src/config.js, src/logger.js, src/server.js, test/config.test.js
model.denied: Nothing was sent to the gemini model.
hint: Run it again with --yes to agree without being asked.
```

La [tarea programada](keep-graphs-up-to-date.md#run-it-as-a-scheduled-job) no pasa `--yes`, así
que no construye esos proyectos.

`local` se rechaza cuando `OLLAMA_BASE_URL` u `OLLAMA_HOST` apuntan a otro equipo, o cuando
`OLLAMA_MODEL` nombra un modelo que Ollama ejecuta en su nube.

<a id="what-is-built"></a>
## Qué se construye

El grafo se construye desde una exportación limpia de un commit. Los ficheros sin confirmar
nunca llegan a un grafo compartido, y no se ejecuta ningún filtro del proyecto: los ficheros
guardados con Git LFS o git-crypt llegan al motor como su puntero o texto cifrado. Un almacén
nuevo excluye ficheros SVG, ficheros de bloqueo, JavaScript minificado, `dist/` y `build/`. El
`exclude` de un proyecto añade patrones a los de por defecto.

<a id="what-is-shared"></a>
## Qué se comparte

Publicar sube a tu almacén `graph.json.gz`, `meta.json` y, si existen, `report.md` y la firma.
Describen tu código, así que protege el almacén como proteges el código. Antes, un
[escaneo de secretos](secrets.md) lee el grafo y su informe.

<a id="what-sharedgraph-never-does"></a>
## Lo que Sharedgraph nunca hace

- No envía telemetría. Habla con tus remotos de Git y, para los proyectos que siguen sus
  [ramas protegidas](protected-branches.md), con la API de su servidor, y con un modelo solo como
  se dice arriba. Los [contadores locales](../reference/configuration.md#local-counts) se quedan
  en tu equipo.
- No escribe ficheros, hooks ni configuración de Git dentro de un proyecto.
- No guarda ni imprime credenciales de una dirección remota.

Más en [Seguridad](../concepts/security.md) y en la
[política de privacidad](../reference/privacy-policy.md).
