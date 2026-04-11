# Referencias bibliográficas (APA 7)

Listado de todas las referencias utilizadas durante el desarrollo de la Actividad 1 de PLN. Cada referencia incluye la fuente en formato APA 7 y una nota sobre dónde y para qué se cita dentro del notebook.

---

## 1. Anthropic — Claude (IA generativa)

**Referencia bibliográfica:**

> Anthropic. (2026). *Claude* (versión del 11 de abril) [Modelo de lenguaje de gran tamaño]. https://claude.ai

**Cita en texto:**
- Paréntesis: `(Anthropic, 2026)`
- Narrativa: `Anthropic (2026)`

**Dónde se usa en el notebook:**
- **Observación sobre la representatividad de la muestra** (posterior a la pregunta 1): se cita como Nivel 2 porque el análisis de las posibles causas de la discrepancia entre la proporción de odio observada (7,48%) y la reportada en la documentación oficial (4,06%) fue generado por la IA sin aporte directo del estudiante.

---

## 2. Fetahi et al. (2025) — Lexical density como feature en detección de odio

**Referencia bibliográfica:**

> Fetahi, E., Susuri, A., Hamiti, M., Kastrati, Z., Canhasi, E., & Misini, A. (2025). Enhancing social media hate speech detection in low-resource languages using transformers and explainable AI. *Social Network Analysis and Mining*, *15*, 82. https://doi.org/10.1007/s13278-025-01497-w

**Cita en texto:**
- Paréntesis: `(Fetahi et al., 2025)`
- Narrativa: `Fetahi et al. (2025)`

**Dónde se usa en el notebook:**
- **Característica adicional 1 — Densidad léxica (TTR)**: se cita para respaldar académicamente la hipótesis de que la densidad léxica es un predictor relevante para la detección automática de discurso de odio. En la Tabla 13 del paper, `lexical_density` aparece entre la segunda y la cuarta posición del ranking de importancia de features con Random Forest (según el método de selección utilizado).

**Nota sobre el contexto del estudio:**
El paper trabaja sobre el **idioma albanés**, no español. No obstante, el hallazgo sobre el valor predictivo de la densidad léxica es conceptualmente generalizable a otras lenguas con recursos NLP limitados o de media disponibilidad.

---

## 3. Said-Hung et al. (2024) — Dataset Hatemedia

**Referencia bibliográfica:**

> Said-Hung, E., Montero-Díaz, J., Ruíz-Iniesta, A., Blanco-Valencia, X., Pérez-Palau, D., De Gregorio-Vicente, O., & Cubillas, J. (2024). *Datos brutos de mensajes publicados en usuarios vinculados a medios informativos digitales españoles en X, FB y Web* [Data set]. Hatemedia Project. https://doi.org/10.6084/m9.figshare.25222118.v3

**Cita en texto:**
- Paréntesis: `(Said-Hung et al., 2024)`
- Narrativa: `Said-Hung et al. (2024)`

**Dónde se usa en el notebook:**
- **Observación sobre la representatividad de la muestra** (posterior a la pregunta 1): se cita como fuente de la proporción oficial de mensajes con odio (4,06%) reportada en la documentación del corpus Hatemedia, frente al 7,48% observado en las primeras 10.000 filas del dataset utilizado en la actividad.

---

## Notas de uso académico (según CLAUDE.md del proyecto)

- **Nivel 1** (IA asiste únicamente con redacción/estructuración): basta con nota al pie declarando el uso, sin cita formal ni referencia bibliográfica.
- **Nivel 2** (se incluye texto generado o adaptado por IA): obligatorio cita formal en texto + referencia completa en la bibliografía.
- Las fuentes proporcionadas por la IA (como el paper de Fetahi et al., 2025) deben verificarse de manera independiente antes de incluirse. Todas las referencias listadas en este documento han sido verificadas.
- La IA nunca aparece como coautora del trabajo.
