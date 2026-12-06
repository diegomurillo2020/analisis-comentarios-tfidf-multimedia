# Análisis de Comentarios con TF-IDF y Adaptación Multimedia (Imágenes + OCR)

Repositorio completo correspondiente a la **Práctica 2** y la **Tarea Final (Adaptación Multimedia)** del Módulo 11.

## Enlaces rápidos

- **Notebook Práctica 2:** [`practica.ipynb`](practica.ipynb)
- **Notebook Tarea Final Multimedia:** [`Tarea_Final_Multimedia/practica_multimedia.ipynb`](Tarea_Final_Multimedia/practica_multimedia.ipynb)
- **Abrir Tarea Final en Google Colab:** [Open In Colab](https://colab.research.google.com/github/diegomurillo2020/analisis-comentarios-tfidf-multimedia/blob/main/Tarea_Final_Multimedia/practica_multimedia.ipynb)

## Estructura del proyecto

### 1. Práctica 2 (raíz del repositorio)
- `practica.ipynb`: Notebook completo (26 bloques comentados y ejecutados) con extracción de `datos/comentarios_cursos.txt`, TF-IDF, clasificación de sentimientos y aspectos (`LogisticRegression`), modelos de secuencias n-gramas, persistencia en MySQL, `ipywidgets` y exportación en `resultados/`.
- `Practica_2_Analisis_de_Comentarios.docx`: Informe editable en formato **APA 7.ª edición**.
- `Practica_2_Analisis_de_Comentarios.pdf`: Capturas del notebook ejecutado, análisis y respuestas.

### 2. Tarea Final: Adaptación Multimedia ([`Tarea_Final_Multimedia/`](Tarea_Final_Multimedia/))
- `Tarea_Final_Multimedia/practica_multimedia.ipynb`: Notebook adaptado para entrada visual (**66 imágenes PNG** en `imagenes_comentarios/`), preprocesamiento con reescalado bicúbico `2x`, OCR con `RapidOCR`, vectorización **TF-IDF**, clasificación supervisada, explicabilidad, persistencia en MySQL (con respaldo automático en SQLite para Google Colab) e interfaz `ipywidgets`.
- `Tarea_Final_Multimedia/Tarea_Final_Multimedia_TFIDF.docx`: Documento Word editable en formato **APA 7.ª edición**.
- `Tarea_Final_Multimedia/Tarea_Final_Multimedia_TFIDF.pdf`: Informe PDF con capturas de ejecución y respuestas.
- `Tarea_Final_Multimedia/resultados/`: Métricas, predicciones OCR y modelo serializado `modelos_multimedia.joblib`.

## Ejecución en Google Colab

Si abres `practica_multimedia.ipynb` en Google Colab, clona primero este repositorio en la sesión para contar con `datos/comentarios_cursos.txt` e `imagenes_comentarios/`:

```bash
!git clone https://github.com/diegomurillo2020/analisis-comentarios-tfidf-multimedia.git
%cd analisis-comentarios-tfidf-multimedia/Tarea_Final_Multimedia
```
