# codeurjc · plantilla de Quarto

Formato de transparencias `codeurjc-revealjs` para [Quarto](https://quarto.org):
el estilo de las transparencias de CodeURJC (barra y títulos en rojo, viñetas
en verde, logo de CodeURJC y portada con la banda negra de autores), sacado del
repositorio de la asignatura DAD para usarlo en cualquier presentación.

## Uso

Proyecto nuevo, con una presentación de ejemplo que enseña todo lo que trae:

```bash
quarto use template codeurjc/quarto-codeurjc
```

Proyecto que ya existe, solo la extensión:

```bash
quarto add codeurjc/quarto-codeurjc
```

Para actualizarla más adelante, se vuelve a ejecutar `quarto add`.

También funciona con una copia local (`quarto use template ~/git/quarto-codeurjc`),
pero entonces Quarto copia todo lo que haya en la carpeta, aunque esté en
`.gitignore`: si has renderizado `template.qmd` ahí, borra antes `template.html`
y `template_files/`.

Y en la cabecera de cada presentación:

```yaml
---
title: "Título"
subtitle: "Asignatura o evento"
author:
  - Nombre Apellido
date: today
license: "CC BY-SA"
format: codeurjc-revealjs
---
```

## Licencia

Tras la portada va una diapositiva «Licencia», como en las transparencias
originales. Sale de los campos estándar de Quarto `license` y `copyright`:

```yaml
license: "CC BY-SA"          # o CC BY, CC BY-NC-SA, CC BY-ND, CC0...
copyright:                   # opcional
  holder: Ana Pérez y Luis Gil
  year: 2026
```

Con un código de Creative Commons basta: la plantilla pone el nombre oficial en
español («Atribución-CompartirIgual 4.0 Internacional») y el enlace a
`…/deed.es`. Otra licencia se describe con `text` y, si la tiene, `url`:

```yaml
license:
  text: "Licencia interna"
  url: "https://example.org/licencia"
```

- Sin `copyright`, el titular son los autores y el año sale de `date` (o el
  actual, si `date` es `today`). `copyright` también admite una frase entera:
  `copyright: "2026 CodeURJC"`.
- Sin `license`, Quarto avisa al renderizar y no hay diapositiva de licencia.
- `license-slide: false` la quita sin aviso. (`license: false` no vale: Quarto
  exige que `license` sea texto o un objeto.)
- Si el mazo ya trae su propia diapositiva con la clase `.nota-licencia`, no se
  añade otra.

Las opciones de reveal.js se pueden seguir cambiando por mazo:

```yaml
format:
  codeurjc-revealjs:
    slide-number: false
```

## Qué hace

| | |
|---|---|
| Portada | Logo grande centrado, título y subtítulo en rojo, fecha arriba a la derecha y banda negra con los autores. Sin `author` no se pinta la banda. |
| Diapositivas | Barra roja arriba, título en rojo, viñetas de primer nivel en verde, logo pequeño arriba a la derecha y número abajo a la derecha. |
| Formato | 16:9, a 1280×720. Un mazo puede pedir otro tamaño en su cabecera (`width` y `height`), pero tiene que ser 16:9: si no lo es, el render falla. |
| Licencia | Tras la portada, una diapositiva con el copyright y la licencia de la cabecera. Ver [Licencia](#licencia). |
| `title-slides` | Una diapositiva que empieza con `---` y sin título recibe el de la anterior. Se desactiva con `title-slides: false`. |
| `show-index` | Antes de cada sección `#` pone un índice con la sección actual en negrita. Se desactiva con `show-index: false` (por ejemplo, si el mazo trae su propia diapositiva de contenidos). |
| Ajuste automático | Si el contenido se sale por abajo, reduce esa diapositiva lo justo para que quepa (hasta un tercio). La portada no se toca. |
| Código | Las líneas largas se parten en vez de salirse por la derecha. Por eso no hay números de línea: el trozo partido quedaría debajo de ellos. Con `wrap-code: false` no se parten; entonces se pueden recuperar los números con `code-line-numbers: true`. |
| PDF | Una diapositiva por página al imprimir desde el navegador (`?print-pdf`). |

Clases para el contenido:

| Clase | Para |
|---|---|
| `::: ejemplo` | Recuadro verde: lo que se puede probar. |
| `::: ejercicio` | Recuadro gris: lo que tiene que hacer el alumnado. |
| `::: aviso` | Recuadro rojo: lo que hay que vigilar. |
| `.small`, `.tiny` | Texto al 75 % y al 60 %. |
| `.etiqueta-ejemplo` | Nombre del proyecto de ejemplo, anclado a la esquina. |
| `.enlace-repo` | Enlace al repositorio de ejemplos, al pie de la diapositiva. |
| `.nota-codigo` | Nota bajo un listado. |

## Fuentes

Corbel y Consolas, las de las plantillas originales, si están instaladas. Si
no, Lato o Source Sans 3 y Cascadia Mono, JetBrains Mono o Source Code Pro.

## Origen

El tema salió de convertir a Quarto las transparencias de Impress de DAD
(`dad-slides`), con los colores del master `codeurjc_final`. La versión de
referencia es la del repositorio `codeurjc/dad` (`_slides/` y
`_extensions/gortazar/title-slides/`): con esta extensión, sus mazos se
renderizan con el mismo HTML y el mismo CSS.

| Fichero | |
|---|---|
| `_extensions/codeurjc/_extension.yml` | El formato y sus opciones por defecto. |
| `_extensions/codeurjc/codeurjc.scss` | El tema. |
| `_extensions/codeurjc/_logo.scss` | El logo de la portada, incrustado. |
| `_extensions/codeurjc/ajuste.html` | El ajuste automático. |
| `_extensions/codeurjc/code-wrap.lua`, `codigo-envuelto.html` | El partido de líneas largas (`wrap-code`). |
| `_extensions/codeurjc/license.lua` | El filtro que pone la diapositiva de licencia. |
| `_extensions/codeurjc/title-slides.lua`, `setext.lua` | El filtro `title-slides` (con `show-index`). |
| `template.qmd` | La presentación de ejemplo. |
