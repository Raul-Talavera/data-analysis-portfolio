# 01 · Análisis de ventas de videojuegos

Proyecto de portfolio en Python + pandas + matplotlib sobre el dataset **`vgsales` de Kaggle** (`vgsales_1.csv`, 16.598 filas).

## Fuente y licencia (recomendación: cita siempre el origen)

> Smith, Gregory. *Video Game Sales* [Dataset]. Kaggle, <https://www.kaggle.com/datasets/gregorut/videogamesales>. Datos obtenidos mediante scraping de [vgchartz.com](https://www.vgchartz.com/); contiene 16.598 juegos con ventas superiores a 100.000 copias. La licencia aparece como *Unknown* en Kaggle; el espejo de Zenodo (<https://doi.org/10.5281/zenodo.5898311>) la registra como CC BY 4.0.

Incluir esta cita en el README (y en el notebook) es lo que hace que un proyecto de portfolio sea verificable y profesional.

## Qué contiene el dataset

| Columna | Significado |
| --- | --- |
| `Rank`, `Name`, `Platform`, `Year`, `Genre`, `Publisher` | Identificación del juego y del lanzamiento |
| `NA_Sales`, `EU_Sales`, `JP_Sales`, `Other_Sales` | Unidades vendidas (millones) por región |
| `Global_Sales` | Total global declarado (millones de unidades) |

**No hay** `precio`, `cantidad` unitaria, fecha completa (solo año), mes, día de la semana ni ciudad. Por eso las consignas iniciales se adaptan a las columnas reales:

| Consigna original | Adaptación aplicada |
| --- | --- |
| Quitar datos vacíos | `dropna()` sobre todas las columnas: se eliminan 307 filas (271 sin `Year`, 58 sin `Publisher`). `"Unknown"` en `Publisher` se conserva como categoría `"Sin editor"` para no perder ventas válidas. Resultado: **16.291 filas**. |
| `total = precio * cantidad` | `total = NA_Sales + EU_Sales + JP_Sales + Other_Sales` (millones de unidades). Coincide con `Global_Sales` salvo diferencias ≤ 0,02 M por redondeo del CSV original. Sin precio no se puede calcular facturación. |
| ¿Qué mes se vendió más? | **¿Qué año se vendió más?** (`Year`) |
| ¿Qué producto se vende más? | **¿Qué videojuego se vende más?** (`Name`, agrupando plataformas del mismo título) |
| ¿Qué ciudad compra más? | **¿Qué región compra más?** (`NA_Sales`, `EU_Sales`, `JP_Sales`, `Other_Sales`) |
| ¿Qué día de la semana se vende más? | **¿Qué género se vende más?** (`Genre`) + extra: **plataforma líder** (`Platform`) |

## Archivos del proyecto

| Archivo | Descripción |
| --- | --- |
| `vgsales_1.csv` | Dataset original de Kaggle (sin modificar) |
| `analisis_ventas.py` | Script reproducible: limpieza, columna `total` y gráficas |
| `analisis_ventas.ipynb` | Notebook con el mismo análisis paso a paso y gráficas ya ejecutadas (GitHub lo renderiza directamente) |
| `requirements.txt` | Dependencias (`pandas`, `matplotlib`; para el notebook también `jupyter`, `nbclient`, `nbformat`) |
| `graficas/*.png` | Gráficas generadas |

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
python analisis_ventas.py
```

Para abrir o re-ejecutar el notebook:

```bash
pip install jupyter nbclient nbformat
jupyter notebook analisis_ventas.ipynb
```

El script imprime el resumen de limpieza y las respuestas, y guarda las gráficas en `graficas/`:

1. `01_ventas_por_anio.png` — ventas totales por año
2. `02_top_juegos.png` — top 10 juegos más vendidos
3. `03_ventas_por_region.png` — ventas por región
4. `04_ventas_por_genero.png` — ventas por género
5. `05_top_plataformas.png` — top 10 plataformas

### Vista previa en GitHub

![Ventas por año](graficas/01_ventas_por_anio.png)
![Top 10 juegos](graficas/02_top_juegos.png)

## Resultados (sobre las 16.291 filas limpias)

- **Año con más ventas:** 2008 · 678,5 M de unidades (seguido de 2009 con 667,1 M).
- **Juego más vendido:** *Wii Sports* · 82,7 M de unidades.
- **Región que más compra:** Norteamérica · 4.327,7 M (casi el doble que Europa, 2.406,7 M).
- **Género más vendido:** Action · 1.721,8 M (seguido de Sports, 1.308,8 M).
- **Plataforma líder:** PS2 · 1.233,6 M.

## Limitaciones y notas para el portfolio

- Las cifras son **unidades estimadas en millones**, no ingresos ni transacciones individuales.
- El año **2020 está incompleto** (0,1 M) y la cobertura del dataset cae después de 2016: no conviene interpretar la caída final como una tendencia de mercado real.
- Agrupar por `Name` suma lanzamientos en distintas plataformas del mismo título (por eso *Super Mario Bros.* aparece con 45,3 M y no con 40,2 M de una sola fila).
- La fuente y licencia ya están citadas arriba y el EDA paso a paso está en `analisis_ventas.ipynb`.
- Si más adelante quieres responder literalmente *precio × cantidad*, *mes*, *ciudad* y *día de la semana*, usa un dataset de transacciones (por ejemplo *Supermarket Sales* o *Online Retail II*, también en Kaggle) como segundo proyecto (`02-analisis-transacciones`).
