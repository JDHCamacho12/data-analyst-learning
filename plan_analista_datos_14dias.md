# Plan intensivo 14 días — Analista de Datos

**Objetivo:** aprobar una prueba técnica real de analista junior/semi (incluida una evaluación tipo TestGorilla).
**Tu punto de partida:** bases sueltas en SQL, Python y Power BI.
**Ritmo:** ~2–3 horas diarias (10–20 h/semana).

---

## Filosofía del plan (léela primero)

**Primero las bases, el cronómetro después.** El reloj no enseña nada; solo presiona. Si te exiges velocidad antes de dominar el tema, lo único que entrenas es a entrar en pánico.

- **Semana 1 → SIN cronómetro.** El objetivo es *resolver bien*, aunque tardes. Correcto antes que rápido.
- **Semana 2 → CON cronómetro progresivo.** Cuando ya resuelves con seguridad, añades tiempo para acostumbrarte a la presión de una prueba real.

**Regla de oro:** por cada hora de teoría, al menos una hora resolviendo ejercicios con tus propias manos. Te evalúan lo que *puedes hacer*, no lo que *reconoces*.

---

## Sobre TestGorilla ("prueba de gorila")

No es una sola prueba: es una plataforma donde cada empresa arma su propia combinación de tests (entre 1 y 5), con un promedio de ~60 minutos. Es **a contrarreloj** y normalmente **no puedes volver a preguntas anteriores**. Para analista de datos suele mezclar:

- **SQL** (consultas de complejidad media) → ya es tu prioridad.
- **Google Sheets / Excel** → muy probable. Lo añadimos.
- **Pruebas cognitivas / de aptitud** (razonamiento lógico, numérico, atención al detalle) → no se "estudian", se entrenan con práctica de formato. Las añadimos.

> No sabrás de antemano qué pruebas exactas te tocan. Por eso lo que de verdad funciona es: dominar lo técnico + acostumbrarte al formato cronometrado.

---

## Prioridades del tiempo

| Área | Peso aprox. | Nota |
|---|---|---|
| SQL | 35% | Sigue siendo lo #1. |
| Python / pandas | 20% | Limpieza y análisis, sin ML. |
| Google Sheets / Excel | 15% | Muy probable en TestGorilla. |
| Power BI | 15% | Para el rol y rondas posteriores. |
| Pruebas cognitivas | 15% | Familiarización con el formato. |

---

# SEMANA 1 — Fundamentos (SIN cronómetro)

> Esta semana NO te cronometres. Tómate tu tiempo, entiende el porqué, equivócate sin prisa.

### Día 1 — SQL: lo básico que SIEMPRE cae
- `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, `DISTINCT`
- Operadores: `AND`, `OR`, `IN`, `BETWEEN`, `LIKE`, `IS NULL`
- Práctica: 10 ejercicios fáciles (LeetCode Database o HackerRank SQL → Basic).
- Meta: filtrar y ordenar una tabla sin dudar.

### Día 2 — SQL: agregaciones
- `GROUP BY`, `HAVING`, y `COUNT/SUM/AVG/MIN/MAX`
- Clave: `WHERE` filtra filas, `HAVING` filtra grupos.
- Práctica: 10 ejercicios de agregación.

### Día 3 — SQL: JOINs (crítico)
- `INNER`, `LEFT`, `RIGHT`, `FULL JOIN`; `UNION` vs `UNION ALL`
- Entiende visualmente qué filas conserva cada uno.
- Práctica: 12 ejercicios con 2–3 tablas.
- Típica: "clientes que NO han comprado" (LEFT JOIN + IS NULL).

### Día 4 — SQL: subconsultas y CTEs
- Subconsultas en `WHERE`, `FROM` y `SELECT`
- CTEs con `WITH ... AS (...)` y `CASE WHEN`
- Práctica: 10 ejercicios. Reescribe una subconsulta como CTE.

### Día 5 — SQL: window functions (el diferenciador)
- `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `LAG()`, `LEAD()`
- `SUM() OVER (PARTITION BY ... ORDER BY ...)` → totales acumulados
- Práctica: 8 ejercicios.
- Típicas: "top 3 por categoría", "crecimiento mes a mes", "2º salario más alto".

### Día 6 — Python + pandas: lo esencial
- Repaso Python: listas, diccionarios, `for`, funciones, comprehensions.
- pandas: `read_csv`, `.head()`, `.info()`, `.describe()`, selección con `.loc`/`.iloc`
- Filtrar: `df[df['edad'] > 30]`, condiciones con `&` y `|`
- Práctica: curso de pandas de Kaggle (gratis), primeras lecciones.

### Día 7 — pandas: transformación
- `groupby().agg()`, `sort_values()`, `value_counts()`, `merge()`, `concat()`
- Nulos: `isnull()`, `dropna()`, `fillna()`; crear columnas, `apply()`, `astype()`
- Práctica: toma un CSV de Kaggle y respóndete 5 preguntas de negocio.

---

# SEMANA 2 — Aplicar + cronómetro progresivo

> A partir de aquí empezamos a medir el tiempo, pero de forma gradual. Primero suelto, luego ajustado.

### Día 8 — pandas: caso real de limpieza (sin reloj)
- Dataset "sucio": fechas mal, nulos, duplicados, texto inconsistente.
- `drop_duplicates()`, `str.strip()`, `str.lower()`, `pd.to_datetime()`
- Límpialo de principio a fin y saca 3 conclusiones.

### Día 9 — Google Sheets / Excel (probable en TestGorilla)
- Fórmulas: `SUM`, `AVERAGE`, `IF`, `COUNTIF`/`SUMIF`, `VLOOKUP`/`XLOOKUP`
- **Tablas dinámicas** (pivot tables) — esto cae mucho.
- Ordenar, filtrar, formato condicional, gráficos básicos.
- Práctica: replica en Sheets un análisis que ya hiciste en pandas.

### Día 10 — Power BI: modelo + DAX básico
- Power Query: importar, limpiar, tipos, quitar duplicados.
- Relaciones (uno-a-muchos), idea de esquema estrella.
- DAX: `SUM`, `CALCULATE`, `FILTER`; medida vs columna calculada.
- (Si vas justo de tiempo, este día es el primer candidato a recortar, NO el SQL.)

### Día 11 — Pruebas cognitivas: FAMILIARIZACIÓN (primero sin reloj)
- Tipos: razonamiento numérico, lógico (series, patrones), verbal, atención al detalle.
- Hoy hazlas **sin cronómetro**: entiende cómo se resuelve cada tipo.
- Recursos: busca "tests de aptitud / razonamiento" gratuitos para practicar formato.

### Día 12 — SQL repaso + PRIMER cronómetro suave
- Repite los temas SQL donde te trabaste.
- Resuelve los "clásicos de entrevista" (abajo), ahora **con un tiempo holgado** (ej. 15 min/ejercicio). El objetivo es acostumbrarte al reloj sin agobio.

### Día 13 — SIMULACRO completo CRONOMETRADO (estilo TestGorilla)
- Como si fuera real, con tiempo ajustado y sin volver atrás.
- 5–6 problemas SQL de dificultad media (StrataScratch / DataLemur / LeetCode).
- 1 ejercicio de limpieza/análisis en pandas o Sheets.
- 1 bloque corto de prueba cognitiva cronometrada.
- Explica en voz alta tu razonamiento.

### Día 14 — Repaso de errores + presentación
- Revisa TODO lo que fallaste en el simulacro (ahí está tu mayor ganancia).
- Prepara cómo explicar tus consultas SQL y tu dashboard de Power BI.
- Repaso ligero de definiciones de entrevista (abajo).
- Descansa bien antes de la prueba.

---

## Los "clásicos" de entrevista SQL (memoriza el patrón, no la respuesta)

1. N-ésimo valor más alto → window function o subconsulta.
2. Encontrar/eliminar duplicados → `GROUP BY ... HAVING COUNT(*) > 1` o `ROW_NUMBER()`.
3. Top N por grupo → `RANK()`/`ROW_NUMBER()` con `PARTITION BY`.
4. Total acumulado → `SUM() OVER (ORDER BY ...)`.
5. Crecimiento mes a mes → `LAG()`.
6. Filas en A que NO están en B → `LEFT JOIN ... WHERE B.id IS NULL`.
7. Porcentaje del total → agregación + `OVER ()`.

---

## Conceptos para preguntas de entrevista

- `WHERE` vs `HAVING`; `INNER` vs `LEFT JOIN`.
- Clave primaria vs foránea; qué es un esquema estrella.
- Medida vs columna calculada en Power BI.
- Cómo manejas datos faltantes o duplicados.
- Dato cualitativo vs cuantitativo.

---

## Recursos gratuitos

**SQL:** LeetCode (lista "SQL 50"), HackerRank, DataLemur, StrataScratch, Mode SQL Tutorial.
**Python/pandas:** cursos gratuitos de Kaggle; "10 minutes to pandas".
**Google Sheets/Excel:** plantillas y guías oficiales; practica tablas dinámicas.
**Power BI:** Microsoft Learn (ruta oficial gratuita); SQLBI para DAX.
**Cognitivas:** tests de aptitud/razonamiento gratuitos para familiarizarte con el formato.

---

## Consejos finales

- **SQL es la prioridad #1.** Si un día rindes poco, sacrifica Power BI antes que SQL.
- **Semana 1 sin reloj, semana 2 con reloj.** No inviertas el orden.
- **Falla rápido y a propósito** en práctica = menos errores en la prueba real.
- **No copies soluciones.** Intenta 10–15 min, mira una pista, cierra y resuélvelo solo.
- **Habla mientras resuelves**: muchas pruebas evalúan tu razonamiento.
- En TestGorilla: lee bien antes de responder, **no puedes volver atrás**, y el tiempo corre aunque cierres la ventana.
