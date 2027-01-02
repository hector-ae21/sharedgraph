---
title: Seguridad
description: Qué comprueba Sharedgraph, cómo protege los ficheros de tu equipo y qué puede y no puede hacer un almacén.
---

Sharedgraph trata la carpeta de un proyecto y un almacén como posiblemente hostiles.

<a id="reading-a-project"></a>
## Leer un proyecto

- Los programas solo se arrancan desde `PATH`, o desde la ruta absoluta indicada en
  `config.yml`. Nunca se ejecuta un programa de dentro de un proyecto. Las rutas de motores en
  `config.yml` deben ser absolutas.
- Leer un proyecto se queda en tu equipo: no descarga nada, no ejecuta ningún hook ni programa
  del repositorio y no reescribe su índice, tampoco en clones parciales.
- Los filtros de Git de un proyecto nunca se ejecutan durante `build`.
- En un clon parcial, las consultas responden con lo que tiene el clon. `build` necesita todos los
  ficheros del commit: `git fetch --refetch --no-filter origin` los trae.

<a id="what-is-checked"></a>
## Qué se comprueba

| Cuándo | Comprobación |
| --- | --- |
| Antes de publicar | Un [escaneo de secretos](../guides/secrets.md) del grafo y su informe |
| Al descargar | Nombres, tamaños, sumas y recuentos. Consulta [cómo se lee un almacén](../guides/store-repository.md#how-it-is-read) |
| Antes de expandir un grafo | Su [firma](../guides/signatures.md), cuando una política la pide |
| Al leer un grafo | Se rechaza un grafo con muchos más valores de los que explica su tamaño, rutas de origen muy largas o un anidamiento muy profundo |
| Al imprimir | El texto de un grafo se entrecomilla y se acota cuando podría leerse como una respuesta, y se eliminan los caracteres de control e invisibles |
| A petición | `sharedgraph verify` comprueba un grafo publicado, o todos con `--all` |

<a id="what-a-store-can-and-cannot-do"></a>
## Qué puede y no puede hacer un almacén

Un almacén puede:

- listar proyectos y grupos, y decir el motor, la política de modelos y las exclusiones de cada
  uno;
- pedir una política de firmas, que solo puede hacer más estricta la tuya;
- permitir un hallazgo de secreto por su huella.

Un almacén no puede:

- ejecutar un programa en tu equipo;
- elegir en quién confías: los firmantes solo se leen de tu `config.yml`;
- enviar contenido a un modelo sin ti: `build` y `sync` necesitan `--yes`, o tu respuesta.

Quien pueda escribir en un almacén puede cambiar lo que contiene, incluidas la política de
modelos y la lista `allow`. Protégelo como proteges el código.

<a id="files-on-your-computer"></a>
## Ficheros de tu equipo

La carpeta de Sharedgraph, con todo su contenido, es privada de tu usuario: modo `0700` en Linux
y macOS; en Windows una lista de acceso para ti, el sistema y los administradores, que no
necesita elevación. Un `SHAREDGRAPH_HOME` que contenga otros ficheros se deja como está, y
`doctor` lo dice. Las copias de seguridad de la configuración de los agentes que guarda contienen
lo que contenían esos ficheros.

<a id="what-leaves-your-computer"></a>
## Qué sale de tu equipo

No hay telemetría. Sharedgraph habla con tus remotos de Git y, para los proyectos que siguen sus
[ramas protegidas](../guides/protected-branches.md), con la API de su servidor. Solo envía
contenido a un [modelo](../guides/privacy-and-models.md) cuando lo permites. En Windows, el
servidor MCP no abre carpetas de red salvo que se haya arrancado en una. La
[política de privacidad](../reference/privacy-policy.md) dice qué se guarda y qué se envía.

Las vulnerabilidades de Git y de los motores quedan fuera de lo que cubre Sharedgraph, igual que
quién puede escribir en tu almacén. Informa de una vulnerabilidad mediante el
[informe privado](https://github.com/hector-ae21/ai_sharedgraph/security/advisories/new).
