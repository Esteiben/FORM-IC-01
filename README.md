# FORM-IC-01 — Investigación individual

## Propósito

Analizo la arquitectura orientada a eventos (EDA) en el sistema Event Delivery de Spotify mediante Google Cloud Pub/Sub y evalúo qué decisiones podría aplicar al sistema de reservas de laboratorios CLAB.

Distingo el diseño documentado en 2019 de sus evoluciones publicadas en 2021 y 2024. Incluyo mi experiencia como usuario, evidencias de lectura anotada y la declaración de uso de inteligencia artificial.

## Archivos

- [`analisis.tex`](analisis.tex): documento principal.
- [`referencias.bib`](referencias.bib): tres publicaciones oficiales y dos referencias académicas con DOI, en formato IEEE mediante `biblatex`.
- [`analisis.pdf`](analisis.pdf): documento compilado, con carátula, una página de análisis y una página de referencias.
- [`capturas/cap1-endsong-event.png`](capturas/cap1-endsong-event.png): mi captura anotada sobre `EndSong`, incorporada al análisis.
- [`capturas/cap2-isolation-per-event-type.png`](capturas/cap2-isolation-per-event-type.png): mi captura anotada sobre aislamiento por tipo.
- [`capturas/cap3-publishing-to-cloud-pubsub.png`](capturas/cap3-publishing-to-cloud-pubsub.png): mi captura anotada sobre publicación en Pub/Sub.

Las capturas contienen fragmentos del artículo de Bartosz Janota y Robert Stephenson, «Spotify’s Event Delivery – Life in the Cloud», Spotify Engineering, 12 de noviembre de 2019: https://engineering.atspotify.com/2019/11/spotifys-event-delivery-life-in-the-cloud. Las anotaciones son mías; no presento el texto ni los diagramas de Spotify como propios.

## Requisitos de compilación

Utilizo **pdfLaTeX** como compilador y **Biber** como procesador bibliográfico, con una distribución TeX que incluya:

- La clase `article`.
- `inputenc`, `fontenc`, `babel` con soporte para español y `geometry`.
- `lmodern`, `microtype`, `graphicx` y `csquotes`.
- `biblatex`, el estilo `biblatex-ieee` y `hyperref`.

Mantengo `referencias.bib` junto a `analisis.tex` y conservo la ruta `capturas/`. Necesito las herramientas `pdflatex` y `biber` disponibles en el entorno.

## Compilación

Desde la raíz del repositorio ejecuto, en este orden:

```sh
pdflatex analisis.tex
biber analisis
pdflatex analisis.tex
pdflatex analisis.tex
```

En Overleaf selecciono **pdfLaTeX** y configuro **`analisis.tex` como archivo principal**. Mantengo la configuración `backend=biber` del documento; no sustituyo Biber por BibTeX.

## Validación y límites

La compilación local con la secuencia indicada produjo tres páginas: carátula, análisis y referencias. Incluyo una captura y la declaración de IA dentro de la página de análisis, sin depender de anexos adicionales.

Presento una investigación documental, no una ejecución experimental de Spotify ni una implementación de EDA en CLAB. Las cifras citadas corresponden a las fechas de sus fuentes; no las atribuyo a mediciones propias ni supongo que describan toda la arquitectura actual de Spotify.
