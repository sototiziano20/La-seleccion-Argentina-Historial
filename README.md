# La Selección Argentina en números ⚽

Análisis exploratorio de los 1.077 partidos de la Selección Argentina a lo largo de su historia, hecho con Python (pandas, NumPy y matplotlib) a partir de un dataset público de Kaggle. Responde cuatro preguntas: cómo le fue en general, cómo cambió su rendimiento por década, contra quién jugó más y cuánto pesa la localía.

## Preguntas

1. ¿Qué porcentaje de partidos ganó, empató y perdió en su historia?
2. ¿Cómo cambió su rendimiento por década?
3. ¿Contra qué rivales jugó más y cómo le fue con cada uno?
4. ¿Rinde mejor de local, de visitante o en cancha neutral?

## Resultados

**1. Historial general:** en 1.077 partidos, Argentina ganó el 55,9%, empató el 23,7% y perdió el 20,4%.

**2. Por década:** hubo dos épocas doradas y un pozo en el medio.
- **1940 (72,9% de victorias):** en esa década no hubo Mundiales por la Segunda Guerra Mundial, así que se jugaron sobre todo competiciones sudamericanas.
- **2020 (77,5%):** es la mejor de la historia, aunque la década todavía no terminó.
- **Entre 1960 y 1980** los resultados cayeron por debajo del 50% de victorias. La década de 1980 fue la de los empates (36%), aun con el título del Mundial 86.

**3. Rivales:** Uruguay es el rival más frecuente, con 184 partidos. Brasil es el único del top 10 con saldo negativo (40 victorias y 41 derrotas). Las 7 derrotas contra Bolivia fueron en La Paz.

**4. Localía:** la Selección rinde mucho mejor de local. Gana el 67,1% y pierde el 9,4%, mientras que de visitante gana el 39,8% y pierde el 32,6%, más del triple que en casa.

## Datos

Dataset [International football results](https://www.kaggle.com/datasets/martj42/international-football-results-from-1872-to-2017) de Mart Jürisoo, publicado en Kaggle. Incluye partidos de selecciones desde 1872 hasta [FECHA].

## Herramientas

Python, pandas, NumPy, matplotlib y Google Colab.

## Cómo verlo

Abrí [`notebooks/analisis.ipynb`](notebooks/analisis.ipynb) o tocá el botón "Open in Colab" que aparece arriba del notebook.
