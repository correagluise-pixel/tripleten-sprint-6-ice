# Ice: análisis de ventas de videojuegos

Proyecto integrado del sprint 6 del curso de ciencia de datos de TripleTen. Estudia patrones de ventas de videojuegos, plataformas, géneros, reseñas y perfiles regionales para orientar decisiones de catálogo y publicidad de la tienda Ice para 2017, con información disponible hasta 2016.

## Contenido

- `Ice.ipynb`: copia del cuaderno aprobado, recuperada desde la entrega de TripleTen. Conserva las salidas y los comentarios del revisor.
- `requirements.txt`: dependencias para trabajar con el análisis.

## Ejecución

1. Crea y activa un entorno virtual de Python.
2. Instala las dependencias con `python -m pip install -r requirements.txt`.
3. Obtén `games.csv` del material de TripleTen y colócalo en `data/games.csv` o en la raíz del repositorio.
4. Inicia `python -m jupyterlab` desde la raíz del repositorio y abre `Ice.ipynb`.
5. Ejecuta las celdas en orden desde un núcleo limpio.

El cuaderno también admite `/datasets/games.csv` dentro de TripleTen y una ruta explícita mediante la variable `ICE_DATASET`. Los datos no se incluyen en el repositorio. Las salidas publicadas son las de la entrega original; no se presentan como una ejecución nueva.

## Alcance del análisis

Incluye preparación de datos, evolución de plataformas, distribución de ventas, correlaciones con reseñas, perfiles regionales y pruebas de hipótesis sobre puntuaciones. Las ventas se agrupan por año de lanzamiento; 2016 puede estar incompleto y las correlaciones no demuestran causalidad. Las unidades y limitaciones de la consigna se documentan en el cuaderno.
