# FORM-IC-01 — Investigación individual

## Propósito

Investigaré la arquitectura orientada a eventos (EDA) en el sistema Event Delivery de Spotify mediante Google Cloud Pub/Sub. Analizaré sus decisiones, beneficios y desafíos, y evaluaré qué podría aplicar al sistema de reservas de laboratorios CLAB.

## Estado

En esta versión establezco la base del repositorio. Todavía no incluyo el análisis, las referencias verificadas, la captura anotada ni el PDF compilado.

## Organización prevista

Prepararé los siguientes archivos:

- `analisis.tex`: documento principal del análisis.
- `referencias.bib`: bibliografía para `biblatex`.
- `capturas/fuente_principal_anotada.png`: evidencia de mi lectura de la fuente principal.
- `analisis.pdf`: documento compilado.

Incluiré en el documento mi ejemplo de primera mano y la declaración de uso de inteligencia artificial.

## Compilación prevista

Utilizaré pdfLaTeX y Biber. Cuando incorpore `analisis.tex` y sus dependencias, ejecutaré desde la raíz:

```sh
pdflatex analisis.tex
biber analisis
pdflatex analisis.tex
pdflatex analisis.tex
```

Necesitaré una distribución TeX con pdfLaTeX, Biber, `biblatex` y el estilo `biblatex-ieee`. Precisaré los demás paquetes cuando prepare el documento.

En Overleaf seleccionaré pdfLaTeX y `analisis.tex` como archivo principal.

Todavía no he comprobado la compilación: en esta versión no incorporo los archivos LaTeX.
