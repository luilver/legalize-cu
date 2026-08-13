# legalize-cu

Legislación de Cuba en formato Markdown, versionada como repositorio git.

Cada ley es un archivo; cada reforma es un commit con la fecha real de publicación oficial. El `git log` de cada ley te muestra su historia completa — cuándo se sancionó, qué artículos se modificaron y por qué norma.

El repositorio recoge 53 normas nacionales de rango superior publicadas en la Gaceta Oficial de la República de Cuba — la Constitución, leyes, códigos, decretos-leyes y decretos — seleccionadas por la propia Gaceta en su catálogo «Algunas legislaciones cubanas». Cada norma es un archivo Markdown. La fuente es exclusivamente PDF (no hay API ni texto completo en HTML): el texto se extrae de la capa de texto de los PDF oficiales. Cada ley se publica como un único archivo con una única versión; las ediciones consolidadas que la Gaceta republica con las reformas incorporadas se documentan como metadatos (fecha y notas de la edición), no como versiones del grafo de reformas.

## Qué contiene

- **Constitución** (`Constitucion-AAAA.md`) — `cu/Constitucion-2019.md`
- **Ley** (`Ley-NNN-AAAA-....md`) — `cu/Ley-143-2021-Proceso-Penal.md`, `cu/Ley-169-2024-Procedimiento-Administrativo.md`
- **Código** (`Ley-NNN-AAAA-Codigo-....md`) — `cu/Ley-59-1987-Codigo-Civil.md`, `cu/Ley-156-2022-Codigo-de-las-Familias.md`
- **Decreto-Ley** (`Decreto-Ley-NNN-AAAA.md`) — `cu/Decreto-Ley-31-2021-Bienestar-Animal.md`
- **Decreto** (`Decreto-NNN-AAAA.md`) — `cu/Decreto-326-2014-Reglamento-Codigo-Trabajo.md`

## Fuente de los datos

- **Gaceta Oficial de la República de Cuba (Ministerio de Justicia)**
  - Portal: https://www.gacetaoficial.gob.cu
  - Catálogo «Algunas legislaciones cubanas»: https://www.gacetaoficial.gob.cu/es/algunas-legislaciones-cubanas
  - Ministerio de Justicia (ediciones de libro): https://www.minjus.gob.cu

## Atribución

> Fuente: Gaceta Oficial de la República de Cuba (Ministerio de Justicia, https://www.gacetaoficial.gob.cu). El texto oficial de orden legislativo, administrativo o judicial no es objeto de protección del derecho de autor según el artículo 9, inciso d), de la Ley No. 154 de 2022 «De los derechos del autor y del artista intérprete». Este repositorio es un espejo **no oficial**; la Gaceta Oficial sigue siendo la única fuente auténtica de la legislación cubana.

## Identificador y nombres de archivo

El identificador coincide con el nombre del archivo (p. ej. `Ley-143-2021-Proceso-Penal`). El año del nombre es el año de aprobación de la propia norma, no el de publicación en la Gaceta (p. ej. `Ley-150-2022`, publicada el 13 de septiembre de 2023); la Constitución usa el año de proclamación. Todos los archivos viven planos en el directorio `cu/`; el rango figura en el frontmatter YAML, no en la ruta.

## Fechas de publicación

`publication_date` es la fecha oficial de la Gaceta (portada de la edición), no la fecha de aprobación. `journal_issue` registra la edición (p. ej. «No. 140 Ordinaria de 2021»).

## Ediciones consolidadas

La Gaceta republica algunas normas como ediciones consolidadas con las reformas incorporadas (p. ej. el Código Civil, «Actualizado 8 de noviembre de 2022»). El contenido es el de la edición consolidada; su procedencia se documenta en `notes` del frontmatter y la fecha corresponde a la de la edición.

## Limitaciones conocidas

- La fuente es exclusivamente PDF; no hay API ni texto completo en HTML. El texto se extrae de la capa de texto de los PDF oficiales, por lo que puede haber pequeñas imperfecciones en la conversión a Markdown.
- La Constitución de 2019 solo se distribuye como PDF escaneado sin capa de texto; es un vacío genuino documentado (frontmatter completo, cuerpo vacío).
- Un mismo PDF puede contener varias normas (p. ej. una edición con varios decretos-leyes); cada norma se corta por su código GOC y se publica como archivo independiente.
- Las imágenes se omiten; las tablas, cuando existen, se conservan como texto continuo.

## Otros países

Este repositorio es parte del proyecto **Legalize**, que mantiene legislación de múltiples países como repos git. Ver https://legalize.dev para el catálogo completo.

## Apoyar

Legalize es libre y abierto. Si este trabajo te resulta útil, puedes ayudar a sostener su alojamiento y desarrollo: [Apoya este proyecto](https://buymeacoffee.com/legalizedev).

## Licencia

- **Código del pipeline**: MIT (https://github.com/legalize-dev/legalize-pipeline)
- **Datos**: Dominio público — el texto oficial de orden legislativo, administrativo o judicial no es objeto de protección del derecho de autor (artículo 9, inciso d), de la Ley No. 154 de 2022 «De los derechos del autor y del artista intérprete»)
