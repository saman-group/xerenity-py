# CLAUDE.md - xerenity-py

<!-- estandares-documentales:inicio v1.4 -->
## Estándares documentales Saman / Xerenity

Este repo sigue https://github.com/saman-group/estandares-documentales. Para
cualquier documento, informe, nota, Excel, dashboard o gráfico, usa la skill
`saman-documentos`. Para presentaciones, primero `saman-narrativa-ejecutiva` y
después `saman-presentations`.

**Marca de este repo: Xerenity (plataforma de datos).** En LaTeX: `\documentclass[xerenity]{saman-nota}` y `\usetheme[xerenity]{saman}`. En código: tokens
`--xerenity-*`. La marca de cada repo sale de `marcas.json` del repo central.

Si no tienes la skill, aplica al menos esto:

- **Nada debe parecer hecho por IA.** La referencia es el *Daily* de Gavekal: prosa
  continua, un margen ancho con notas cortas y serif justificada.
- **LaTeX (XeLaTeX) con la clase `saman-nota.cls`** para todo documento que se lee.
  Los gráficos en pgfplots y las tablas en booktabs. Nunca HTML impreso a PDF, Word
  generado por código ni matplotlib con el estilo por defecto.
- **Prohibido:** filas de tarjetas con cifras, cajas con barra de color, grillas de
  cajas, esquinas redondeadas, fondos tintados, subtítulos en forma de pregunta,
  documentos de preguntas y respuestas, viñetas que abren con negrita, negritas
  dentro de los párrafos, títulos largos con dos puntos, muletillas y emojis.
- **Forma de una nota:** un título de 3 a 9 palabras que afirma algo; el primer
  párrafo con el hallazgo; el último con qué hacer.
- **Cifras** con unidad, fecha de corte y fuente; nunca inventadas (`[PENDIENTE: …]`).
  Formato `1.234,5` y `9,9 %`.
- **Tres marcas, una forma de escribir:** Saman WM S.A.S. para risk management
  («Saman Risk Management», verde `#193E36`), Saman WM LLC para wealth management (azul `#08364E`, opción `[llc]`) y
  Xerenity para la plataforma de datos (`#302B63`, Inter, opción `[xerenity]`). Qué
  marca lleva cada repo: `docs/09-marcas-por-repo.md`. Serif en el cuerpo en las
  tres. En código usa los tokens `--saman-*`, `--saman-llc-*` o `--xerenity-*`.
- **Nombres:** `AAAA-MM-DD_<cliente-o-area>_<tipo>_<tema>_v<N>.<ext>`. Los docs del
  repo, en kebab-case dentro de `docs/`. Las salidas generadas, en `output/` (ignorado
  por git). Nunca datos de clientes en el repo.

Excepciones de este repo al estándar (con su razón): _ninguna_.
<!-- estandares-documentales:fin -->
