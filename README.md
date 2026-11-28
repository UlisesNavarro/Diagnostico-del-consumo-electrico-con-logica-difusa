# Diagnóstico del consumo eléctrico con lógica difusa

Proyecto A de Inteligencia Artificial (TecNM, Campus Culiacán).
Equipo: [Ulises Navarro Mejia], [Eduardo Agustin Aguirre Grijalva]

La aplicación pronostica con **Chronos-Bolt Tiny** el consumo agregado de los electrodomésticos para los siguientes 10 minutos (P10, P50 y P90). Lo compara con el consumo habitual de la misma franja y le asigna una **prioridad de revisión de 0 a 100** con un sistema difuso **Sugeno de orden cero**. Además, evalúa recomendaciones de ahorro tomadas de publicaciones de la **CFE** a partir de los datos que reporta el usuario sobre sus aparatos.

## Contenido

| Archivo | Qué es |
|---|---|
| `diagnostico_consumo_difuso.ipynb` | Notebook con toda la solución (pronóstico, sistema difuso, reglas CFE, pruebas H1–H3 y C1–C6, configuraciones adicionales) |
| `requirements.txt` | Dependencias |
| `figuras/` | Gráficas que genera el notebook (se crea al ejecutarlo) |
| `resultados/` | Tablas CSV de cada prueba (se crea al ejecutarlo) |

## Ejecución local

```bash
python -m venv venv
venv\Scripts\activate            # Windows
# source venv/bin/activate       # Linux / Mac
pip install -r requirements.txt
jupyter notebook diagnostico_consumo_difuso.ipynb
```

Después: **Kernel → Restart & Run All**. Se recomienda Python 3.10 – 3.12.

- La primera vez se descargan el dataset y el modelo de Hugging Face, así que hace falta internet. Luego todo corre en CPU.
- La sección 11-E descarga además `chronos-bolt-small` (~190 MB). Si no se quiere, poner `PROBAR_SMALL = False`.
- Sin internet: guardar el CSV de la partición train como `data/train.csv` y el notebook lo leerá de ahí.

## Enlaces

- Modelo: https://huggingface.co/amazon/chronos-bolt-tiny
- Dataset: https://huggingface.co/datasets/hoangbang/smart-home-energy-prediction (partición `train`, columnas `date` y `Appliances`)
- Ficha original: https://archive.ics.uci.edu/dataset/374/appliances-energy-prediction
- CFE, *Somos más que ahorro* (2024): https://app.cfe.mx/Libros/LIBRO_Somos_mas_que_ahorro.pdf
- CFE, *¡Y se hizo la luz!* (2023): https://app.cfe.mx/Libros/LIBRO_se_hizo_la_luz.pdf
