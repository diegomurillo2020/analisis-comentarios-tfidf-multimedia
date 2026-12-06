# Tarea Final: Adaptación de un Modelo de Predicción con TF-IDF para Datos Multimedia

Adaptación de la **Práctica 2** para procesar **imágenes** (`PNG`/`JPG`) mediante reconocimiento óptico de caracteres (**OCR** con `RapidOCR`), extracción de descriptores visuales (`Pillow`), vectorización **TF-IDF**, clasificación supervisada de **sentimiento** y **aspecto** (`LogisticRegression`), persistencia en **MySQL** (con respaldo automático en `SQLite` para Google Colab) e interfaz interactiva con `ipywidgets`.

## Estructura de la carpeta

- `practica_multimedia.ipynb`: Notebook principal comentado y ejecutado íntegramente.
- `datos/comentarios_cursos.txt`: Corpus textual base para el entrenamiento del vectorizador TF-IDF y los clasificadores.
- `imagenes_comentarios/`: 60 imágenes PNG generadas a partir de la partición de prueba (`IMG_001.png`–`IMG_060.png`) y 6 imágenes externas inéditas (`EXT_01.png`–`EXT_06.png`).
- `resultados/`: Tablas CSV de predicciones/métricas, base SQLite de respaldo y modelo serializado `modelos_multimedia.joblib`.
- `.env`: Credenciales locales de conexión a MySQL (`127.0.0.1:3306`, base `comentarios_cursos`).
- `Tarea_Final_Multimedia_TFIDF.pdf`: Informe entregable con capturas del notebook ejecutado y respuestas a las preguntas de análisis.

## Cómo ejecutar en Google Colab o Jupyter local

1. Sube esta carpeta completa a tu repositorio de GitHub o abre `practica_multimedia.ipynb` directamente en Google Colab.
2. En **Google Colab**, asegúrate de tener `datos/comentarios_cursos.txt` disponible en el directorio de trabajo (o clonado desde tu repositorio) y ejecuta todas las celdas en orden (`Entorno de ejecución -> Ejecutar todas`).
3. La Celda 1 instala automáticamente `rapidocr-onnxruntime`, `pillow` y el resto de dependencias; si no hay un servidor MySQL activo en Colab, el **Bloque 12** cambia automáticamente a almacenamiento local en `resultados/imagenes_analizadas.sqlite`.
