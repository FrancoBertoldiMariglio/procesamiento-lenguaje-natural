# Detalle de spaCy - Clases principales

Resumen de las tres clases fundamentales de spaCy utilizadas en la Actividad 1 de PLN.
Fuente: documentacion oficial de spaCy (https://spacy.io/api).

---

## 1. `Doc` - El documento procesado

Cuando se ejecuta `doc = nlp("un texto")`, se obtiene un objeto `Doc`. Es el contenedor principal que almacena toda la informacion linguistica del texto procesado.

### Propiedades y metodos clave

| Propiedad/Metodo | Que hace | Ejemplo |
|---|---|---|
| `len(doc)` | Cantidad total de tokens | `len(doc)` -> `5` |
| `for token in doc` | Iterar token por token | `for t in doc: print(t.text)` |
| `doc.sents` | Generador de oraciones (cada una es un `Span`) | `list(doc.sents)` |
| `doc.ents` | Tupla de entidades nombradas (NER) | `doc.ents` -> `(España, Madrid)` |
| `doc.text` | El texto original como string | `doc.text` -> `"un texto"` |
| `doc.noun_chunks` | Generador de frases nominales base | `list(doc.noun_chunks)` |
| `doc.vector` | Vector numerico (1D numpy array) del documento | Para similitud semantica |
| `doc.similarity(other)` | Similitud coseno con otro Doc/Span/Token | `doc1.similarity(doc2)` |
| `doc.count_by(attr_id)` | Diccionario de frecuencias por atributo | Contar POS tags, etc. |

### Notas importantes

- `doc.sents` es un **generador**, no una lista. Para contar oraciones hay que hacer `list(doc.sents)` o `sum(1 for _ in doc.sents)`.
- `doc.ents` devuelve objetos `Span`, cada uno con `.label_` (tipo de entidad: `PER`, `LOC`, `ORG`, etc.) y `.text` (el texto de la entidad).

---

## 2. `Token` - Cada palabra/simbolo individual

Cada elemento dentro de un `Doc` es un `Token`. Contiene toda la informacion linguistica a nivel de palabra.

### Atributos principales

| Atributo | Tipo | Descripcion | Ejemplo ("corriendo") |
|---|---|---|---|
| `token.text` | str | El texto tal cual aparece | `"corriendo"` |
| `token.lemma_` | str | Lema (forma base sin flexion) | `"correr"` |
| `token.pos_` | str | Categoria gramatical universal (POS) | `"VERB"` |
| `token.tag_` | str | POS de grano fino | Depende del modelo |
| `token.dep_` | str | Relacion de dependencia sintactica | `"ROOT"` |
| `token.morph` | MorphAnalysis | Analisis morfologico completo | `VerbForm=Ger` |
| `token.ent_type_` | str | Tipo de entidad NER (vacio si no es entidad) | `""` |
| `token.is_stop` | bool | Es stop word? | `False` |
| `token.is_alpha` | bool | Solo contiene caracteres alfabeticos? | `True` |
| `token.is_punct` | bool | Es signo de puntuacion? | `False` |
| `token.is_digit` | bool | Solo contiene digitos? | `False` |
| `token.is_space` | bool | Es espacio en blanco? | `False` |
| `token.shape_` | str | Patron ortografico | `"xxxx"` |
| `token.idx` | int | Posicion (offset) del caracter en el documento | `0` |

### Notas importantes

- Los atributos con `_` al final (como `lemma_`, `pos_`) devuelven **strings legibles**. Sin el `_` (como `lemma`, `pos`) devuelven IDs numericos internos. Siempre usar la version con `_`.
- `is_alpha` reconoce caracteres acentuados (`a`, `e`, `i`, `o`, `u`, `n`) como alfabeticos (usa Unicode, no solo ASCII).
- `is_alpha` es util para filtrar puntuacion y numeros al contar "palabras reales": `[t for t in doc if t.is_alpha]`.

---

## 3. `MorphAnalysis` - Genero, numero y mas

Se accede via `token.morph`. Contiene las propiedades morfologicas segun el estandar Universal Dependencies (UD).

### Como usarlo

```python
token = doc[0]  # por ejemplo "gatos"

# Obtener genero
token.morph.get("Gender")   # -> ["Masc"]

# Obtener numero
token.morph.get("Number")   # -> ["Plur"]

# Ver todo el analisis como string
str(token.morph)            # -> "Gender=Masc|Number=Plur"

# Como diccionario
token.morph.to_dict()       # -> {"Gender": "Masc", "Number": "Plur"}

# Verificar si existe un par feature=valor
"Gender=Masc" in token.morph  # -> True

# Cantidad de pares feature/valor
len(token.morph)              # -> 2
```

### Valores comunes en espanol

| Feature | Valores posibles | Aplica a |
|---|---|---|
| `Gender` | `Masc`, `Fem` | Sustantivos, adjetivos, determinantes |
| `Number` | `Sing`, `Plur` | Sustantivos, adjetivos, verbos |
| `Person` | `1`, `2`, `3` | Verbos conjugados |
| `Tense` | `Past`, `Pres`, `Fut` | Verbos finitos |
| `Mood` | `Ind`, `Sub`, `Imp` | Solo verbos finitos (`VerbForm=Fin`) |
| `VerbForm` | `Fin`, `Inf`, `Ger`, `Part` | Todos los verbos |

### Distincion importante: `Mood` vs `VerbForm`

Son features distintas que no deben confundirse:

- **`Mood`** (modo verbal): indica el modo de un verbo finito (indicativo, subjuntivo, imperativo). Solo tiene sentido cuando `VerbForm=Fin`.
- **`VerbForm`** (forma verbal): clasifica la forma del verbo (finito, infinitivo, gerundio, participio).

Un gerundio como "corriendo" tiene `VerbForm=Ger`, **no** `Mood=Ger`. Los gerundios, infinitivos y participios no tienen modo porque no son formas finitas del verbo. El `Mood` solo aplica cuando el verbo esta conjugado (`VerbForm=Fin`).

### Notas importantes

- `morph.get("Gender")` devuelve una **lista** (puede estar vacia `[]` si el token no tiene genero, como un adverbio). Siempre verificar que no este vacia antes de acceder al valor.
- Para analizar combinaciones de genero/numero, se combinan `morph.get("Gender")` y `morph.get("Number")` por cada token.
